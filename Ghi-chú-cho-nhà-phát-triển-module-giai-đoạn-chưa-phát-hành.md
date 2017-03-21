Tại đây ghi nhận các thay đổi nhằm thông báo cho các nhà phát triển khác cập nhật kho của mình mà không cần phải cài lại module mất công.

Quy ước ghi:

```
Ngày cập nhật
Nội dung
Câu lệnh SQL hoặc code
```

### 21/03/2017

Thêm một số cấu hình

```sql
INSERT INTO `nv4_ca_nhac_config` (`config_name`, `config_value_default`, `config_value_vi`) VALUES ('limit_singers_displayed', '3', NULL);
INSERT INTO `nv4_ca_nhac_config` (`config_name`, `config_value_default`, `config_value_vi`) VALUES ('various_artists', 'Various Artists', NULL);
INSERT INTO `nv4_ca_nhac_config` (`config_name`, `config_value_default`, `config_value_vi`) VALUES ('unknow_singer', 'Unknow Singer', NULL);
INSERT INTO `nv4_ca_nhac_config` (`config_name`, `config_value_default`, `config_value_vi`) VALUES ('arr_code_prefix_singer', 'at', NULL);
INSERT INTO `nv4_ca_nhac_config` (`config_name`, `config_value_default`, `config_value_vi`) VALUES ('arr_code_prefix_playlist', 'pl', NULL);
INSERT INTO `nv4_ca_nhac_config` (`config_name`, `config_value_default`, `config_value_vi`) VALUES ('arr_code_prefix_album', 'ab', NULL);
INSERT INTO `nv4_ca_nhac_config` (`config_name`, `config_value_default`, `config_value_vi`) VALUES ('arr_code_prefix_video', 'mv', NULL);
INSERT INTO `nv4_ca_nhac_config` (`config_name`, `config_value_default`, `config_value_vi`) VALUES ('arr_code_prefix_cat', 'gr', NULL);
INSERT INTO `nv4_ca_nhac_config` (`config_name`, `config_value_default`, `config_value_vi`) VALUES ('arr_code_prefix_song', 'so', NULL);
INSERT INTO `nv4_ca_nhac_config` (`config_name`, `config_value_default`, `config_value_vi`) VALUES ('arr_op_alias_prefix_song', '', NULL);
INSERT INTO `nv4_ca_nhac_config` (`config_name`, `config_value_default`, `config_value_vi`) VALUES ('arr_op_alias_prefix_album', 'album-', NULL);
INSERT INTO `nv4_ca_nhac_config` (`config_name`, `config_value_default`, `config_value_vi`) VALUES ('gird_albums_percat_nums', '12', NULL);
INSERT INTO `nv4_ca_nhac_config` (`config_name`, `config_value_default`, `config_value_vi`) VALUES ('gird_albums_incat_nums', '24', NULL);
INSERT INTO `nv4_ca_nhac_config` (`config_name`, `config_value_default`, `config_value_vi`) VALUES ('view_singer_show_header', '1', NULL);
INSERT INTO `nv4_ca_nhac_config` (`config_name`, `config_value_default`, `config_value_vi`) VALUES ('view_singer_headtext_length', '150', NULL);
INSERT INTO `nv4_ca_nhac_config` (`config_name`, `config_value_default`, `config_value_vi`) VALUES ('arr_view_singer_tabs_alias_song', 'bai-hat', NULL);
INSERT INTO `nv4_ca_nhac_config` (`config_name`, `config_value_default`, `config_value_vi`) VALUES ('arr_view_singer_tabs_alias_album', 'album', NULL);
INSERT INTO `nv4_ca_nhac_config` (`config_name`, `config_value_default`, `config_value_vi`) VALUES ('arr_view_singer_tabs_alias_video', 'video', NULL);
INSERT INTO `nv4_ca_nhac_config` (`config_name`, `config_value_default`, `config_value_vi`) VALUES ('arr_view_singer_tabs_alias_profile', 'tieu-su', NULL);
INSERT INTO `nv4_ca_nhac_config` (`config_name`, `config_value_default`, `config_value_vi`) VALUES ('view_singer_main_num_songs', '10', NULL);
INSERT INTO `nv4_ca_nhac_config` (`config_name`, `config_value_default`, `config_value_vi`) VALUES ('view_singer_main_num_videos', '12', NULL);
INSERT INTO `nv4_ca_nhac_config` (`config_name`, `config_value_default`, `config_value_vi`) VALUES ('view_singer_main_num_albums', '12', NULL);
INSERT INTO `nv4_ca_nhac_config` (`config_name`, `config_value_default`, `config_value_vi`) VALUES ('view_singer_detail_num_songs', '30', NULL);
INSERT INTO `nv4_ca_nhac_config` (`config_name`, `config_value_default`, `config_value_vi`) VALUES ('view_singer_detail_num_videos', '24', NULL);
INSERT INTO `nv4_ca_nhac_config` (`config_name`, `config_value_default`, `config_value_vi`) VALUES ('view_singer_detail_num_albums', '24', NULL);
INSERT INTO `nv4_ca_nhac_config` (`config_name`, `config_value_default`, `config_value_vi`) VALUES ('arr_funcs_sitetitle_album', 'Album mới, album hot nhiều ca sỹ', NULL);
INSERT INTO `nv4_ca_nhac_config` (`config_name`, `config_value_default`, `config_value_vi`) VALUES ('arr_funcs_keywords_album', 'album, album moi, album hot', NULL);
INSERT INTO `nv4_ca_nhac_config` (`config_name`, `config_value_default`, `config_value_vi`) VALUES ('arr_funcs_description_album', 'Album mới , album hot tuyển chọn các ca sỹ Việt Nam và quốc tế.', NULL);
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