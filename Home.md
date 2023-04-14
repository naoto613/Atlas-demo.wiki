phoenixとelixirで書かれたプログラムがあります。以下はその中の処理の一部で単一のSKUを更新するための処理です。
updateメソッドからupdate_skuが呼ばれてデータが更新されています。

def update(conn, %{"id" => id, "sku" => params}) do
    with %User{id: current_user_id} <- AvalonWeb.Plug.current_resource(conn),
         {:ok, %SKU{} = sku} <- SKUContext.update_sku(id, params, current_user_id),
         %ProductVersion{} = product_version <-
           ProductVersionContext.get_product_version(sku.product_version_id),
         %Product{} = product <-
           ProductContext.get_product(product_version.product_id, :no_children) do
      AvalonEvent.send({:product_version, product_version})

      render(conn, "show.json", sku: sku, product: product)
    else
      {:error, %Ecto.Changeset{} = changeset} ->
        {:error, Error.invalid(changeset)}

      {:error, :not_exists} ->
        {:error, Error.not_exists()}
    end
  end

def update_sku(id, attrs, user_id) do
    Multi.new()
    |> Multi.run("get_sku", fn _, _ ->
      id
      |> get_sku_for_update()
      |> then(fn
        %{} = sku -> {:ok, sku}
        nil -> {:error, :not_exists}
      end)
    end)
    |> Multi.update("update_sku", fn %{"get_sku" => sku} ->
      update_changeset(sku, attrs, user_id)
    end)
    |> Multi.merge(fn %{"get_sku" => sku} ->
      sku.goods_units
      |> Enum.map(fn goods_unit ->
        changeset = GoodsUnitContext.unsafe_put_default_delivery_service(goods_unit)

        Multi.update(
          Multi.new(),
          {:update_good_unit_delivery_service, goods_unit.id},
          changeset
        )
      end)
      |> Enum.reduce(Multi.new(), &Multi.append(&2, &1))
    end)
    |> add_cooperation_event(%EventConfig{
      destination: :ISOLDE,
      schema: "product_versions",
      task_name: "update_sku",
      gen_args_function: &%{"id" => &1.product_version_id}
    })
    |> Repo.transaction()
    |> broadcast_cooperation_event()
    |> then(fn
      {:ok, %{"update_sku" => sku}} -> {:ok, get_sku(sku.id)}
      {:error, _, %Ecto.Changeset{} = changeset, _} -> {:error, changeset}
      {:error, _, :not_exists, _} -> {:error, :not_exists}
    end)
  end


updateメソッドが受け取っているparamsは以下の形式です
{
  ancestorCode
  assemblyType
  description
  directShippingUnitPrice
  domesticVendorId
  domesticVendor
  id
  installationTime
  isCto
  isDirectShipping
  isMadeInJapan
  isOwnWarehouse
  janCode
  maxNumberOfShippingDays
  minNumberOfShippingDays
  orderingBaseInformation {
  containerLoadingCbm
  firstMoq
  id
  loadability20ft
  loadability40ft
  loadability40hq
  moqRemark
  moqUnitId
  normalMoq
  pcsCount
}
  overseasVendorId
  overseasVendor
  planId
  previousSkuId
  printCode
  productVariationId
  productVersionId
  status
  topImageUrl
  tradeBaseInformation{
  estimatedExpense20ft
  estimatedExpense40hq
  id
  fob
  poDescription
  remark
  wholesalePrice
  wholesalePriceType
}
  vaioMItemIntegrationValue: {
  id
  moqText
  poPackingId
  skuId
}
  vendorBarcode
  vendorProductCode
  vendorProductColor
  vendorProductNameJa
  warrantyPeriod
}

上記の記述を元に以下の要件を満たすコードを書いてください。
1. フロントエンドから第一引数としてCSVを、第二引数として更新したい対象の項目を受け取る
2. 更新したい対象の項目は先ほど書いたparamsで定義した特定の一つの項目であり、ネストした項目の中の1項目の場合もある
3. CSVのフォーマットは一列目にSKUを特定するためのancestorCodeが、2列目に2.で指定した特定の項目が記述されている
4.受け取ったCSVと更新したい対象の項目をもとに、先ほど書いたupdateを流用して、CSVに記載された行数分ancestorCodeからSKUを特定して更新したい対象の項目を更新する一括更新処理を実行する


defmodule SKUUpdater do
  require Logger

  def update_csv_fields(csv_file, field_name) do
    # CSVファイルをパースしてSKUのancestorCodeと更新したい項目を取得する
    csv = File.read!(csv_file) |> CSV.decode(headers: true)
    sku_fields = Enum.map(csv, &{&1.ancestorCode, &1[field_name]})

    # SKUを一括更新する
    Enum.map(sku_fields, fn {ancestor_code, field_value} ->
      update_sku_by_ancestor_code(ancestor_code, %{field_name => field_value})
    end)
  end

  def update_sku_by_ancestor_code(ancestor_code, attrs) do
    with {:ok, sku} <- SKUContext.get_sku_by_ancestor_code(ancestor_code),
         {:ok, _} <- SKUContext.update_sku(sku.id, attrs, current_user_id) do
      Logger.info("SKU #{ancestor_code} was updated with #{inspect attrs}")
    else
      {:error, :not_exists} ->
        Logger.warn("SKU #{ancestor_code} does not exist")

      {:error, %Ecto.Changeset{} = changeset} ->
        Logger.error("Failed to update SKU #{ancestor_code} with #{inspect attrs}: #{inspect changeset.errors}")
    end
  end
end


defmodule CsvUpdater do
  def update(csv_path, field_name) do
    csv = File.read(csv_path)
    rows = csv |> CSV.decode
    updates = rows |> Enum.map(fn [ancestor_code, value] -> {ancestor_code, %{field_name => value}} end)
    Repo.transaction(fn ->
      updates |> Enum.each(fn {ancestor_code, attrs} ->
        sku = Sku.find_by_ancestor_code(ancestor_code)
        sku
        |> Map.put(:attrs, attrs)
        |> Sku.update()
        if is_binary(field_name) do
          sku_id = sku.id
          case field_name do
            "containerLoadingCbm" ->
              ordering_base_info = OrderingBaseInformation.find_by_sku_id(sku_id)
              ordering_base_info
              |> Map.put(:container_loading_cbm, value)
              |> OrderingBaseInformation.update()
            _ -> # handle other field names
          end
        end
      end)
    end)
  end
end