- 엔티티 디디엘

```sql
CREATE TABLE `board` (
  `id` INT NOT NULL AUTO_INCREMENT,
  `title` VARCHAR(45) NOT NULL,
  `contents` VARCHAR(45) NOT NULL,
  `category` VARCHAR(45) NOT NULL,
  `date_time` DATETIME NOT NULL,
  `is_deleted` INT NOT NULL,
  PRIMARY KEY (`id`));
```