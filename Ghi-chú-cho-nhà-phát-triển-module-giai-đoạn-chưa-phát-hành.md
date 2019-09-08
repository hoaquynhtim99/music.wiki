Tại đây ghi nhận các thay đổi nhằm thông báo cho các nhà phát triển khác cập nhật kho của mình mà không cần phải cài lại module mất công.

Quy ước ghi:

```
Ngày cập nhật
Nội dung
Câu lệnh SQL hoặc code
```

### 08/09/2019

```sql
INSERT INTO `nv4_ca_nhac_config` (`config_name`, `config_value_default`, `config_value_vi`) VALUES ('current_chart_time', '0', NULL);
```

Chỉnh lại danh sách yêu thích bài hát, album, MV của thành viên

```sql
ALTER TABLE `nv4_ca_nhac_user_favorite_albums` ADD `is_removed` TINYINT(1) NOT NULL DEFAULT '0' COMMENT 'Đã loại bỏ' AFTER `time_add`, ADD `time_removed` INT(11) NOT NULL DEFAULT '0' COMMENT 'Thời gian loại bỏ' AFTER `is_removed`, ADD INDEX `is_removed` (`is_removed`);

ALTER TABLE `nv4_ca_nhac_user_favorite_videos` ADD `is_removed` TINYINT(1) NOT NULL DEFAULT '0' COMMENT 'Đã loại bỏ' AFTER `time_add`, ADD `time_removed` INT(11) NOT NULL DEFAULT '0' COMMENT 'Thời gian loại bỏ' AFTER `is_removed`, ADD INDEX `is_removed` (`is_removed`);

ALTER TABLE `nv4_ca_nhac_user_favorite_songs` ADD `is_removed` TINYINT(1) NOT NULL DEFAULT '0' COMMENT 'Đã loại bỏ' AFTER `time_add`, ADD `time_removed` INT(11) NOT NULL DEFAULT '0' COMMENT 'Thời gian loại bỏ' AFTER `is_removed`, ADD INDEX `is_removed` (`is_removed`);
```

### 18/08/2019

Thêm chức năng bảng xếp hạng âm nhạc

```sql
CREATE TABLE IF NOT EXISTS nv4_ca_nhac_charts (
  chart_id int(11) unsigned NOT NULL AUTO_INCREMENT,
  chart_week smallint(3) unsigned NOT NULL DEFAULT '0' COMMENT 'Tuần',
  chart_year smallint(5) unsigned NOT NULL DEFAULT '0' COMMENT 'Năm',
  chart_time int(11) unsigned NOT NULL DEFAULT '0' COMMENT 'Unix timestamp tại thứ 2 của tuần',
  cat_id smallint(4) unsigned NOT NULL DEFAULT '0' COMMENT 'Thể loại ví dụ Việt Nam, Âu Mĩ, Hàn Quốc',
  object_name varchar(10) NOT NULL DEFAULT '' COMMENT 'Loại xếp hạng: song,album,video',
  object_id int(11) unsigned NOT NULL DEFAULT '0' COMMENT 'ID đối tượng',
  view_hits int(11) unsigned NOT NULL DEFAULT '0' COMMENT 'Số lượt nghe',
  view_rate double unsigned NOT NULL DEFAULT '0' COMMENT 'Trọng số điểm nghe',
  like_hits int(11) unsigned NOT NULL DEFAULT '0' COMMENT 'Số lượt yêu thích',
  like_rate double NOT NULL DEFAULT '0' COMMENT 'Trọng số yêu thích',
  comment_hits int(11) unsigned NOT NULL DEFAULT '0' COMMENT 'Số lượt bình luận',
  comment_rate double NOT NULL DEFAULT '0' COMMENT 'Trọng số bình luận',
  share_hits int(11) unsigned NOT NULL DEFAULT '0' COMMENT 'Số lượt chia sẻ',
  share_rate double NOT NULL DEFAULT '0' COMMENT 'Trọng số chia sẻ',
  summary_scores double NOT NULL DEFAULT '0' COMMENT 'Tổng số điểm quy đổi',
  summary_order smallint(3) unsigned NOT NULL DEFAULT '0' COMMENT 'Xếp hạng từ 1 đến 100',
  PRIMARY KEY chart_id (chart_id),
  KEY chart_week (chart_week),
  KEY chart_year (chart_year),
  KEY chart_time (chart_time),
  KEY cat_id (cat_id),
  KEY object_name (object_name),
  KEY object_id (object_id),
  KEY summary_scores (summary_scores),
  KEY summary_order (summary_order)
) ENGINE=MyISAM;

CREATE TABLE IF NOT EXISTS nv4_ca_nhac_chart_tmps (
  chart_id int(11) unsigned NOT NULL AUTO_INCREMENT,
  chart_week smallint(3) unsigned NOT NULL DEFAULT '0' COMMENT 'Tuần',
  chart_year smallint(5) unsigned NOT NULL DEFAULT '0' COMMENT 'Năm',
  chart_time int(11) unsigned NOT NULL DEFAULT '0' COMMENT 'Unix timestamp tại thứ 2 của tuần',
  cat_id smallint(4) unsigned NOT NULL DEFAULT '0' COMMENT 'Thể loại ví dụ Việt Nam, Âu Mĩ, Hàn Quốc',
  object_name varchar(10) NOT NULL DEFAULT '' COMMENT 'Loại xếp hạng: song,album,video',
  object_id int(11) unsigned NOT NULL DEFAULT '0' COMMENT 'ID đối tượng',
  view_hits int(11) unsigned NOT NULL DEFAULT '0' COMMENT 'Số lượt nghe',
  like_hits int(11) unsigned NOT NULL DEFAULT '0' COMMENT 'Số lượt yêu thích',
  comment_hits int(11) unsigned NOT NULL DEFAULT '0' COMMENT 'Số lượt bình luận',
  share_hits int(11) unsigned NOT NULL DEFAULT '0' COMMENT 'Số lượt chia sẻ',
  summary_scores double NOT NULL DEFAULT '0' COMMENT 'Tổng số điểm quy đổi',
  PRIMARY KEY chart_id (chart_id),
  KEY chart_week (chart_week),
  KEY chart_year (chart_year),
  KEY chart_time (chart_time),
  KEY cat_id (cat_id),
  KEY object_name (object_name),
  KEY object_id (object_id),
  KEY summary_scores (summary_scores)
) ENGINE=MyISAM;

CREATE TABLE IF NOT EXISTS nv4_ca_nhac_chart_categories (
  cat_id smallint(4) unsigned NOT NULL AUTO_INCREMENT,
  cat_code varchar(2) NOT NULL COMMENT 'Ký tự A-Z0-9. Độ dài 2 ký tự.',
  resource_cover varchar(255) NOT NULL COMMENT 'Cover mặc định',
  time_add int(11) unsigned NOT NULL DEFAULT '0' COMMENT 'Tạo lúc',
  time_update int(11) unsigned NOT NULL DEFAULT '0' COMMENT 'Cập nhật lúc',
  cat_ids text NOT NULL COMMENT 'ID các thể loại thuộc BXH, phân cách bởi dấu phảy',
  weight smallint(4) unsigned NOT NULL DEFAULT '0' COMMENT 'Sắp thứ tự',
  status smallint(4) NOT NULL DEFAULT '0',
  PRIMARY KEY (cat_id),
  UNIQUE KEY cat_code (cat_code),
  KEY status (status)
) ENGINE=MyISAM;

ALTER TABLE nv4_ca_nhac_chart_categories
    ADD vi_cat_name varchar(250) NOT NULL DEFAULT '',
    ADD vi_cat_alias varchar(250) NOT NULL DEFAULT '',
    ADD vi_cat_absitetitle varchar(250) NOT NULL DEFAULT '',
    ADD vi_cat_abintrotext text NOT NULL,
    ADD vi_cat_abkeywords text NOT NULL,
    ADD vi_cat_abbodytext text NOT NULL,
    ADD vi_cat_mvsitetitle varchar(250) NOT NULL DEFAULT '',
    ADD vi_cat_mvintrotext text NOT NULL,
    ADD vi_cat_mvkeywords text NOT NULL,
    ADD vi_cat_mvbodytext text NOT NULL,
    ADD vi_cat_sositetitle varchar(250) NOT NULL DEFAULT '',
    ADD vi_cat_sointrotext text NOT NULL,
    ADD vi_cat_sokeywords text NOT NULL,
    ADD vi_cat_sobodytext text NOT NULL;
```

### 11/03/2018

Thêm thống kê số comment cho các đối tượng

```sql
ALTER TABLE `nv4_ca_nhac_songs` ADD `stat_comments` INT(11) UNSIGNED NOT NULL DEFAULT '0' COMMENT 'Số bình luận' AFTER `stat_likes`;
ALTER TABLE `nv4_ca_nhac_albums` ADD `stat_comments` INT(11) UNSIGNED NOT NULL DEFAULT '0' COMMENT 'Số bình luận' AFTER `stat_likes`;
ALTER TABLE `nv4_ca_nhac_videos` ADD `stat_comments` INT(11) UNSIGNED NOT NULL DEFAULT '0' COMMENT 'Số bình luận' AFTER `stat_likes`;
```

Tích hợp comment

```sql
INSERT INTO nv4_config (lang, module, config_name, config_value) VALUES ('vi', 'ca-nhac', 'auto_postcomm', '0');
INSERT INTO nv4_config (lang, module, config_name, config_value) VALUES ('vi', 'ca-nhac', 'allowed_comm', '4');
INSERT INTO nv4_config (lang, module, config_name, config_value) VALUES ('vi', 'ca-nhac', 'view_comm', '6');
INSERT INTO nv4_config (lang, module, config_name, config_value) VALUES ('vi', 'ca-nhac', 'setcomm', '4');
INSERT INTO nv4_config (lang, module, config_name, config_value) VALUES ('vi', 'ca-nhac', 'activecomm', '1');
INSERT INTO nv4_config (lang, module, config_name, config_value) VALUES ('vi', 'ca-nhac', 'emailcomm', '0');
INSERT INTO nv4_config (lang, module, config_name, config_value) VALUES ('vi', 'ca-nhac', 'adminscomm', '');
INSERT INTO nv4_config (lang, module, config_name, config_value) VALUES ('vi', 'ca-nhac', 'sortcomm', '0');
INSERT INTO nv4_config (lang, module, config_name, config_value) VALUES ('vi', 'ca-nhac', 'captcha', '1');
INSERT INTO nv4_config (lang, module, config_name, config_value) VALUES ('vi', 'ca-nhac', 'perpagecomm', '5');
INSERT INTO nv4_config (lang, module, config_name, config_value) VALUES ('vi', 'ca-nhac', 'timeoutcomm', '360');
INSERT INTO nv4_config (lang, module, config_name, config_value) VALUES ('vi', 'ca-nhac', 'allowattachcomm', '0');
INSERT INTO nv4_config (lang, module, config_name, config_value) VALUES ('vi', 'ca-nhac', 'alloweditorcomm', '0');
```

### 07/03/2018

Thêm bảng chứa file lời bài hát

```sql
CREATE TABLE IF NOT EXISTS nv4_ca_nhac_songs_caption (
  song_id int(11) unsigned NOT NULL,
  caption_lang varchar(10) NOT NULL,
  caption_file varchar(255) NOT NULL DEFAULT '' COMMENT 'File lời bài hát',
  caption_data text NOT NULL COMMENT 'Dữ liệu dạng text',
  is_default tinyint(1) NOT NULL DEFAULT '0',
  weight smallint(4) unsigned NOT NULL DEFAULT '0' COMMENT 'Sắp thứ tự',
  status smallint(4) NOT NULL DEFAULT '0',
  UNIQUE KEY song_id (song_id, caption_lang),
  KEY is_default (is_default),
  KEY status (status)
) ENGINE=MyISAM;

ALTER TABLE `nv4_ca_nhac_songs` ADD `caption_supported` VARCHAR(250) NOT NULL DEFAULT '' COMMENT 'Các ngôn ngữ hỗ trợ lời karaoke có dạng vi,en,fr,...' AFTER `show_inhome`, ADD INDEX `caption_supported` (`caption_supported`);
```

### 25/02/2018

Thêm một số cấu hình

```sql
INSERT INTO `nv4_ca_nhac_config` (`config_name`, `config_value_default`, `config_value_vi`) VALUES ('res_default_album_avatar', 'albums/album-art-cover.jpg', NULL);
INSERT INTO `nv4_ca_nhac_config` (`config_name`, `config_value_default`, `config_value_vi`) VALUES ('res_default_singer_avatar', 'artists/singer-art.jpg', NULL);
INSERT INTO `nv4_ca_nhac_config` (`config_name`, `config_value_default`, `config_value_vi`) VALUES ('res_default_author_avatar', 'artists/singer-art.jpg', NULL);
INSERT INTO `nv4_ca_nhac_config` (`config_name`, `config_value_default`, `config_value_vi`) VALUES ('res_default_video_avatar', 'videos/video-art-cover.jpg', NULL);
```

### 27/03/2017

```sql
ALTER TABLE `nv4_ca_nhac_artists` ADD `vi_artist_alphabet` VARCHAR(1) NOT NULL DEFAULT '' AFTER `vi_artist_alias`;
ALTER TABLE `nv4_ca_nhac_artists` ADD INDEX `vi_artist_alphabet` (`vi_artist_alphabet`);
```

### 24/03/2017

Thêm một số cấu hình

```sql
INSERT INTO `nv4_ca_nhac_config` (`config_name`, `config_value_default`, `config_value_vi`) VALUES ('arr_funcs_sitetitle_video', 'Video, MV nhạc chọn lọc', NULL);
INSERT INTO `nv4_ca_nhac_config` (`config_name`, `config_value_default`, `config_value_vi`) VALUES ('arr_funcs_keywords_video', 'video, mv, video nhac, mv nhac', NULL);
INSERT INTO `nv4_ca_nhac_config` (`config_name`, `config_value_default`, `config_value_vi`) VALUES ('arr_funcs_description_video', 'Video, MV mới nhất tuyển chọn MV chất lượng cao của các ca sỹ trong nước và quốc tế.', NULL);
INSERT INTO `nv4_ca_nhac_config` (`config_name`, `config_value_default`, `config_value_vi`) VALUES ('arr_funcs_sitetitle_singer', 'Nghệ sĩ, ca sĩ Việt Nam và quốc tế', NULL);
INSERT INTO `nv4_ca_nhac_config` (`config_name`, `config_value_default`, `config_value_vi`) VALUES ('arr_funcs_keywords_singer', 'ca sy, nghe sy, profile nghe sy', NULL);
INSERT INTO `nv4_ca_nhac_config` (`config_name`, `config_value_default`, `config_value_vi`) VALUES ('arr_funcs_description_singer', 'Nghệ sĩ, ca sĩ thông tin các nghệ sỹ, ca sỹ trong nước và quốc tế', NULL);

INSERT INTO `nv4_ca_nhac_config` (`config_name`, `config_value_default`, `config_value_vi`) VALUES ('gird_videos_percat_nums', '12', NULL);
INSERT INTO `nv4_ca_nhac_config` (`config_name`, `config_value_default`, `config_value_vi`) VALUES ('gird_videos_incat_nums', '24', NULL);
```

### 23/03/2017

Bổ sung cấu hình ảnh chia sẻ

```sql
INSERT INTO `nv4_ca_nhac_config` (`config_name`, `config_value_default`, `config_value_vi`) VALUES ('fb_share_image', '/themes/default/images/music/fb-share.jpg', NULL);
INSERT INTO `nv4_ca_nhac_config` (`config_name`, `config_value_default`, `config_value_vi`) VALUES ('fb_share_image_witdh', '1910', NULL);
INSERT INTO `nv4_ca_nhac_config` (`config_name`, `config_value_default`, `config_value_vi`) VALUES ('fb_share_image_height', '1000', NULL);
INSERT INTO `nv4_ca_nhac_config` (`config_name`, `config_value_default`, `config_value_vi`) VALUES ('fb_share_image_mime', 'image/jpeg', NULL);
```

### 22/03/2017

Gộp bảng singers và authors thành artists

```sql
DROP TABLE `nv4_ca_nhac_authors`;
RENAME TABLE `nv4_ca_nhac_singers` TO `nv4_ca_nhac_artists`;
ALTER TABLE `nv4_ca_nhac_artists` CHANGE `singer_id` `artist_id` SMALLINT(4) UNSIGNED NOT NULL AUTO_INCREMENT, CHANGE `singer_code` `artist_code` VARCHAR(5) CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci NOT NULL COMMENT 'Ký tự A-Z0-9. Độ dài 5 ký tự.', CHANGE `singer_birthday` `artist_birthday` INT(11) UNSIGNED NOT NULL DEFAULT '0' COMMENT 'Sinh nhật', CHANGE `singer_birthday_lev` `artist_birthday_lev` SMALLINT(4) UNSIGNED NOT NULL DEFAULT '0' COMMENT '1,2,3', CHANGE `vi_singer_name` `vi_artist_name` VARCHAR(250) CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci NOT NULL DEFAULT '', CHANGE `vi_singer_alias` `vi_artist_alias` VARCHAR(250) CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci NOT NULL DEFAULT '', CHANGE `vi_singer_searchkey` `vi_artist_searchkey` VARCHAR(250) CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci NOT NULL DEFAULT '', CHANGE `vi_singer_nickname` `vi_artist_nickname` VARCHAR(255) CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci NOT NULL DEFAULT '', CHANGE `vi_singer_realname` `vi_artist_realname` VARCHAR(255) CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci NOT NULL DEFAULT '', CHANGE `vi_singer_hometown` `vi_artist_hometown` VARCHAR(255) CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci NOT NULL DEFAULT '', CHANGE `vi_singer_prize` `vi_artist_prize` TEXT CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci NOT NULL, CHANGE `vi_singer_info` `vi_artist_info` MEDIUMTEXT CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci NOT NULL, CHANGE `vi_singer_introtext` `vi_artist_introtext` TEXT CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci NOT NULL, CHANGE `vi_singer_keywords` `vi_artist_keywords` TEXT CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci NOT NULL;

ALTER TABLE `nv4_ca_nhac_artists` DROP INDEX `singer_code`, ADD UNIQUE `artist_code` (`artist_code`) USING BTREE;
ALTER TABLE `nv4_ca_nhac_artists` DROP INDEX `vi_singer_searchkey`, ADD INDEX `vi_artist_searchkey` (`vi_artist_searchkey`) USING BTREE;

ALTER TABLE `nv4_ca_nhac_artists` ADD `artist_type` SMALLINT(4) UNSIGNED NOT NULL DEFAULT '0' COMMENT '0: Ca sĩ, 1: Nhạc sĩ, 2: Ca+Nhạc sĩ' AFTER `artist_code`;
ALTER TABLE `nv4_ca_nhac_artists` ADD INDEX `artist_type` (`artist_type`);

ALTER TABLE `nv4_ca_nhac_artists` CHANGE `vi_artist_nickname` `vi_singer_nickname` VARCHAR(255) CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci NOT NULL DEFAULT '', CHANGE `vi_artist_prize` `vi_singer_prize` TEXT CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci NOT NULL, CHANGE `vi_artist_info` `vi_singer_info` MEDIUMTEXT CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci NOT NULL, CHANGE `vi_artist_introtext` `vi_singer_introtext` TEXT CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci NOT NULL, CHANGE `vi_artist_keywords` `vi_singer_keywords` TEXT CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci NOT NULL;

ALTER TABLE `nv4_ca_nhac_artists` 
ADD vi_author_nickname varchar(255) NOT NULL DEFAULT '' AFTER `vi_singer_nickname`,
ADD vi_author_prize text NOT NULL AFTER vi_author_nickname,
ADD vi_author_info mediumtext NOT NULL AFTER vi_author_prize,
ADD vi_author_introtext text NOT NULL AFTER vi_author_info,
ADD vi_author_keywords text NOT NULL AFTER vi_author_introtext;

ALTER TABLE `nv4_ca_nhac_artists` CHANGE `stat_albums` `stat_singer_albums` INT(11) UNSIGNED NOT NULL DEFAULT '0' COMMENT 'Số albums của ca sĩ', CHANGE `stat_songs` `stat_singer_songs` INT(11) UNSIGNED NOT NULL DEFAULT '0' COMMENT 'Số bài hát của ca sĩ', CHANGE `stat_videos` `stat_singer_videos` INT(11) UNSIGNED NOT NULL DEFAULT '0' COMMENT 'Số video của ca sĩ';

ALTER TABLE `nv4_ca_nhac_artists` ADD `stat_author_songs` INT(11) UNSIGNED NOT NULL DEFAULT '0' COMMENT 'Số bài hát của nhạc sĩ' AFTER `stat_singer_videos`, ADD `stat_author_videos` INT(11) UNSIGNED NOT NULL DEFAULT '0' COMMENT 'Số video của nhạc sĩ' AFTER `stat_author_songs`;
```

Xóa thư mục upload `authors` và `authors_cover`. Đổi thư mục `singers` thành `artists` và `singers_cover` thành `artist_cover`

```sql
UPDATE `nv4_ca_nhac_artists` SET `resource_avatar`=REPLACE(`resource_avatar`, 'singers/', 'artists/');
UPDATE `nv4_ca_nhac_artists` SET `resource_cover`=REPLACE(`resource_cover`, 'singers_cover/', 'artists_cover/');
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