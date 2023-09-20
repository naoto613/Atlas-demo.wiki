DELIMITER //

CREATE PROCEDURE UpdatePiNo()
BEGIN
    DECLARE done INT DEFAULT 0;
    DECLARE piNoToUpdate VARCHAR(255);
    DECLARE cur CURSOR FOR SELECT piNo FROM OrderRequest WHERE piNo LIKE '%XXXXX';

    DECLARE CONTINUE HANDLER FOR NOT FOUND SET done = 1;

    OPEN cur;

    read_loop: LOOP
        FETCH cur INTO piNoToUpdate;
        IF done THEN
            LEAVE read_loop;
        END IF;

        -- 末尾の"XXXXX"を除外して更新
        UPDATE OrderRequest
        SET piNo = SUBSTRING(piNo, 1, LENGTH(piNo) - 5)
        WHERE piNo = piNoToUpdate;
    END LOOP;

    CLOSE cur;
END //

DELIMITER ;
