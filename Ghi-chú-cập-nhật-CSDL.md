### 05/03/2019

Thay đổi chức năng yêu cầu chỉnh sửa thông tin ngoài site

```sql
ALTER TABLE `nv4_member_manager_queue` CHANGE `belgiumschool` `belgiumschool` VARCHAR(250) NOT NULL DEFAULT '' COMMENT 'Trường đã học tại Bỉ', CHANGE `learningtasks` `learningtasks` VARCHAR(250) NOT NULL DEFAULT '' COMMENT 'Nhiệm vụ học tập', CHANGE `branch` `branch` VARCHAR(250) NOT NULL DEFAULT '' COMMENT 'Ngành học', CHANGE `concernarea` `concernarea` VARCHAR(250) NOT NULL DEFAULT '' COMMENT 'Lĩnh vực quan tâm';
```

### 31/01/2019

Bổ sung một số trường thông tin

```sql
ALTER TABLE `nv4_member_manager_queue` 
ADD `first_name` VARCHAR(100) NOT NULL DEFAULT '' AFTER `checknum`, 
ADD `last_name` VARCHAR(100) NOT NULL DEFAULT '' AFTER `first_name`, 
ADD `birthday` INT(11) UNSIGNED NOT NULL DEFAULT '0' AFTER `last_name`, 
ADD `email` VARCHAR(100) NOT NULL DEFAULT '' COMMENT 'Thay đổi email mới' AFTER `birthday`;
```

### 30/01/2019

Thêm chức năng duyệt thông tin chỉnh sửa của hội viên qua phần mềm

```sql
CREATE TABLE IF NOT EXISTS nv4_member_manager_queue (
 user_id mediumint(8) unsigned NOT NULL COMMENT 'ID hội viên sửa',
 checknum varchar(250) NOT NULL COMMENT 'Mã kiểm tra',
 workplace varchar(250) NOT NULL DEFAULT '' COMMENT 'Cơ quan làm việc hiện tại',
 phone varchar(250) NOT NULL DEFAULT '' COMMENT 'Điện thoại',
 belgiumschool smallint(4) unsigned NOT NULL DEFAULT '0' COMMENT 'Trường đã học tại Bỉ',
 vnschool smallint(4) unsigned NOT NULL DEFAULT '0' COMMENT 'Trường đã học tại Việt Nam',
 course varchar(250) NOT NULL DEFAULT '' COMMENT 'Khóa',
 studytime_from smallint(4) unsigned NOT NULL DEFAULT '0' COMMENT 'Thời gian bắt đầu học',
 studytime_to smallint(4) unsigned NOT NULL DEFAULT '0' COMMENT 'Thời gian kết thúc học',
 learningtasks smallint(4) unsigned NOT NULL DEFAULT '0' COMMENT 'Nhiệm vụ học tập',
 othernote text NOT NULL COMMENT 'Ghi chú',
 edutype smallint(4) unsigned NOT NULL DEFAULT '0' COMMENT 'Loại hình đào tạo',
 address varchar(250) NOT NULL DEFAULT '' COMMENT 'Địa chỉ liên hệ',
 fb_twitter varchar(250) NOT NULL DEFAULT '' COMMENT 'FB/Twitter',
 contactsocial varchar(250) NOT NULL DEFAULT '' COMMENT 'Zalo/Messenger/Viber',
 branch smallint(4) unsigned NOT NULL DEFAULT '0' COMMENT 'Ngành học',
 concernarea smallint(4) unsigned NOT NULL DEFAULT '0' COMMENT 'Lĩnh vực quan tâm',
 contactinfo text NOT NULL COMMENT 'Thông tin liên hệ',
 editreason text NOT NULL COMMENT 'Lý do thay đổi',
 lastupdate int(11) unsigned NOT NULL DEFAULT '0' COMMENT 'Lần chỉnh sửa cuối',
 status tinyint(1) unsigned NOT NULL DEFAULT '0' COMMENT '0: Chưa xác nhận, 1: Đã xác nhận',
 verificationtime int(11) unsigned NOT NULL DEFAULT '0' COMMENT 'Thời gian xác nhận email',
 PRIMARY KEY (user_id),
 KEY checknum (checknum),
 KEY status (status),
 KEY verificationtime (verificationtime)
) ENGINE=InnoDB;
```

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
) ENGINE=InnoDB;

CREATE TABLE IF NOT EXISTS nv4_category_manager_concernarea (
 id SMALLINT(4) UNSIGNED NOT NULL AUTO_INCREMENT,
 title VARCHAR(250) NOT NULL DEFAULT '' COMMENT 'Tiêu đề',
 description TEXT NOT NULL COMMENT 'Mô tả',
 status TINYINT(1) UNSIGNED NOT NULL DEFAULT '1' COMMENT 'Hiển thị, ẩn',
 weight SMALLINT(4) UNSIGNED NOT NULL DEFAULT '0' COMMENT 'Thứ tự',
 PRIMARY KEY (id), UNIQUE (title(190))
) ENGINE=InnoDB;
```