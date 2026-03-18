# Sử dụng PHP 8.2 với Alpine Linux
FROM php:8.2-fpm-alpine

# Cài đặt các công cụ hỗ trợ phiên bản điều khiển mã nguồn và xử lý file nén
# Hỗ trợ làm việc với Git
RUN apk add --no-cache git
# Hỗ trợ giải nén file .zip
RUN apk add --no-cache unzip
# Công cụ tải và gửi yêu cầu HTTP
RUN apk add --no-cache curl

# Cài đặt các công cụ cần thiết để xây dựng extension PHP
# Công cụ tự động hóa cấu hình
RUN apk add --no-cache autoconf
# Trình biên dịch C
RUN apk add --no-cache gcc
# Trình biên dịch C++
RUN apk add --no-cache g++
# Công cụ tự động hóa xây dựng
RUN apk add --no-cache make
# Thư viện phát triển C
RUN apk add --no-cache libc-dev
# Header của nhân Linux (cần thiết cho một số extension)
RUN apk add --no-cache linux-headers

# Cài đặt các thư viện liên quan đến đồ họa và xử lý ảnh
# Thư viện xử lý PNG
RUN apk add --no-cache libpng-dev
# Thư viện xử lý JPEG
RUN apk add --no-cache libjpeg-turbo-dev
# Thư viện phông chữ FreeType
RUN apk add --no-cache freetype-dev

# Cài đặt các thư viện khác để hỗ trợ extension PHP
# Thư viện XML
RUN apk add --no-cache libxml2-dev
# Thư viện xử lý biểu thức chính quy (regex) cho mbstring
RUN apk add --no-cache oniguruma-dev
# Hỗ trợ làm việc với file nén
RUN apk add --no-cache zip
# Thư viện hỗ trợ xử lý file .zip trong PHP
RUN apk add --no-cache libzip-dev

# Cấu hình extension gd để hỗ trợ xử lý đồ họa (yêu cầu freetype và jpeg)
RUN docker-php-ext-configure gd --with-freetype --with-jpeg

# Cài đặt các extension PHP thường dùng
# Hỗ trợ kết nối cơ sở dữ liệu MySQL qua PDO
RUN docker-php-ext-install pdo_mysql
# Hỗ trợ xử lý chuỗi đa byte
RUN docker-php-ext-install mbstring
# Hỗ trợ đọc thông tin metadata của ảnh
RUN docker-php-ext-install exif
# Hỗ trợ điều khiển quy trình xử lý song song
RUN docker-php-ext-install pcntl
# Hỗ trợ tính toán số học chính xác cao
RUN docker-php-ext-install bcmath
# Hỗ trợ xử lý đồ họa (PNG, JPEG, FreeType)
RUN docker-php-ext-install gd
# Hỗ trợ xử lý file nén .zip
RUN docker-php-ext-install zip


# Cài đặt xdebug cố định với phiên bản 3.4.1
RUN pecl install xdebug-3.4.1 \
    && docker-php-ext-enable xdebug

# Dọn dẹp cache để giảm kích thước image
RUN rm -rf /tmp/* /var/cache/apk/*

# Cài đặt Composer
COPY --from=composer:2.6 /usr/bin/composer /usr/bin/composer

# Copy tệp php.ini (nếu có tùy chỉnh cấu hình PHP)
COPY php.ini /usr/local/etc/php/

# Cấp quyền cho thư mục làm việc (nếu cần)
RUN chown -R www-data:www-data /var/www/html && chmod -R 755 /var/www/html

# Cổng mặc định
EXPOSE 9000

# Lệnh khởi động PHP-FPM
CMD ["php-fpm"]
