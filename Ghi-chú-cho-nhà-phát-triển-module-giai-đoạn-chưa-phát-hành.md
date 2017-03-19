Tại đây ghi nhận các thay đổi nhằm thông báo cho các nhà phát triển khác cập nhật kho của mình mà không cần phải cài lại module mất công.

Quy ước ghi:

```
Ngày cập nhật
Nội dung
Câu lệnh SQL hoặc code
```

### 19/03/2017

Sửa bảng bài hát

```sql
ALTER TABLE `nv4_ca_nhac_songs` 
CHANGE `album_id` `album_ids` VARCHAR(250) CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci NOT NULL DEFAULT '' COMMENT 'Danh sách album của bài hát có dạng id1,id2,id3,...';

ALTER TABLE `nv4_ca_nhac_songs` DROP INDEX `album_id`, ADD INDEX `album_ids` (`album_ids`) USING BTREE;
```

### 18/03/2017

Sửa bảng danh mục

```sql
ALTER TABLE `nv4_ca_nhac_categories` 
CHANGE `vi_cat_introtext` `vi_cat_abintrotext` TEXT CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci NOT NULL, 
CHANGE `vi_cat_keywords` `vi_cat_abkeywords` TEXT CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci NOT NULL;

ALTER TABLE `nv4_ca_nhac_categories` ADD `vi_cat_absitetitle` VARCHAR(250) NOT NULL DEFAULT '' AFTER `vi_cat_alias`;

ALTER TABLE `nv4_ca_nhac_categories` 
ADD `vi_cat_mvsitetitle` VARCHAR(250) NOT NULL DEFAULT '' AFTER `vi_cat_abkeywords`, 
ADD `vi_cat_mvintrotext` TEXT NOT NULL AFTER `vi_cat_mvsitetitle`, 
ADD `vi_cat_mvkeywords` TEXT NOT NULL AFTER `vi_cat_mvintrotext`;
```

Thêm trường cấu hình hiển thị ở trang list

```sql
ALTER TABLE `nv4_ca_nhac_categories` ADD `show_inalbum` TINYINT(1) UNSIGNED NOT NULL DEFAULT '0' AFTER `time_update`, ADD `show_invideo` TINYINT(1) UNSIGNED NOT NULL DEFAULT '0' AFTER `show_inalbum`;
```

### 17/03/2017

Thay đổi cấu trúc bảng config

```sql
ALTER TABLE `nv4_ca_nhac_config` CHANGE `config_value_vi` `config_value_vi` VARCHAR(255) CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci NULL DEFAULT NULL;
```

Thêm một số trường cho bảng định dạng bài hát và video:

```sql
ALTER TABLE `nv4_ca_nhac_quality_song` ADD `online_supported` TINYINT(1) UNSIGNED NOT NULL DEFAULT '0' AFTER `time_update`;
ALTER TABLE `nv4_ca_nhac_quality_video` ADD `online_supported` TINYINT(1) UNSIGNED NOT NULL DEFAULT '0' AFTER `time_update`;

ALTER TABLE `nv4_ca_nhac_quality_song` ADD `weight` SMALLINT(4) UNSIGNED NOT NULL DEFAULT '0' COMMENT 'Sắp thứ tự' AFTER `is_default`;
ALTER TABLE `nv4_ca_nhac_quality_video` ADD `weight` SMALLINT(4) UNSIGNED NOT NULL DEFAULT '0' COMMENT 'Sắp thứ tự' AFTER `is_default`;

ALTER TABLE `nv4_ca_nhac_quality_song` ADD INDEX `online_supported` (`online_supported`);
ALTER TABLE `nv4_ca_nhac_quality_video` ADD INDEX `online_supported` (`online_supported`);
```

Đổi thư mục upload `music/album` thành `music/albums`