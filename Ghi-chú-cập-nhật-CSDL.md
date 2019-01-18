### 18/01/2019

Thêm CSDL quản lý các trường đã học tại Việt Nam, lĩnh vực quan tâm

```sql
CREATE TABLE IF NOT EXISTS nv4_category_manager_vnschool (
 id SMALLINT(4) UNSIGNED NOT NULL AUTO_INCREMENT,
 title VARCHAR(250) NOT NULL DEFAULT '' COMMENT 'Tiêu đề',
 description TEXT NOT NULL COMMENT 'Mô tả',
 status TINYINT(1) UNSIGNED NOT NULL DEFAULT '1' COMMENT 'Hiển thị, ẩn',
 weight SMALLINT(4) UNSIGNED NOT NULL DEFAULT '0' COMMENT 'Thứ tự',
 PRIMARY KEY (id), UNIQUE (title(190))
) ENGINE=MyISAM;

CREATE TABLE IF NOT EXISTS nv4_category_manager_concernarea (
 id SMALLINT(4) UNSIGNED NOT NULL AUTO_INCREMENT,
 title VARCHAR(250) NOT NULL DEFAULT '' COMMENT 'Tiêu đề',
 description TEXT NOT NULL COMMENT 'Mô tả',
 status TINYINT(1) UNSIGNED NOT NULL DEFAULT '1' COMMENT 'Hiển thị, ẩn',
 weight SMALLINT(4) UNSIGNED NOT NULL DEFAULT '0' COMMENT 'Thứ tự',
 PRIMARY KEY (id), UNIQUE (title(190))
) ENGINE=MyISAM;
```