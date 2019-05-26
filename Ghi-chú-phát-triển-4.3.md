> Các ghi chú phát triển kể từ phiên bản 4.3.00. Trong giai đoạn phát hành module chính thức, người dùng vẫn không nên sửa vào giao diện để hạn chế phải cập nhật giao diện.

### Hỗ trợ add lời bài hát dạng file word, pdf

```sql
ALTER TABLE `nv4_ca_nhac_songs_caption` ADD `caption_pdf` VARCHAR(255) NOT NULL DEFAULT '' COMMENT 'File lời bài hát dạng xem trực tuyến' AFTER `caption_file`;
```
