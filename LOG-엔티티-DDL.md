```
CREATE TABLE `log` (
  `id` INT NOT NULL AUTO_INCREMENT,
  `title` VARCHAR(45) NOT NULL,
  `category` VARCHAR(45) NOT NULL,
  `action` VARCHAR(45) NOT NULL,
  `logcol` VARCHAR(45) NOT NULL,
  `date_time` DATETIME NOT NULL,
  PRIMARY KEY (`id`));
```