# Điều kiện cần là phải tham gia vào apple developer program (có phí), nếu không có thì sẽ không lấy được key từ apple để làm được
## Sử dụng [Dịch vụ của phonegap](https://build.phonegap.com) để build ra ipa
## Quá trình lấy key (giả sử đã tham gia vào apple developer program)
+ Chạy 2 lệnh dưới đây: 
``` 
openssl genrsa -out ios-dev.key 2048
openssl req -new -key ios-dev.key -out ios-dev.csr
```
+ Trong quá trình trên sẽ được hỏi password, password này sẽ được dùng unlock file
+ Kết quả trên sẽ được 2 file ios-dev.key và ios-dev.csr ***(dữ 2 file này kỹ mất là thôi lun)***
+ Vào trang https://developer.apple.com/account, đăng nhập và vào mục Certificates, Identifiers & Profiles (mục này sẽ có nếu bạn đã tham gia vào apple developer program)
+ Để tạo được ipa thì cần 2 file đó là Certificates(phàn production) và Provisioning Profiles (mục Distribution) vào 2 phần đó và hoàn thành những chỉ dẫn để có được file cần thiết (file csr được sử dụng trong quá trình này)
+ Kết quả là được 2 file có đuôi .cer và .mobileprovision **( vd ios_distribution.cer và ios_provisioning.mobileprovision)**
+ Từ file .cer ta sẽ tạo ra file .p12 bằng openssl (trên windown hoặc linux)
+ Chạy các lệnh sau thay đổi tên file .cer hay .pem cho phù hợp
```
openssl x509 -in ios_distribution.cer -inform DER -out ios_distribution.pem -outform PEM
openssl pkcs12 -export -inkey ios-dev.key -in ios_distribution.pem -out ios_distribution.p12
```
+ Kết quả là sẽ được file có đuôi .p12 :smile: (vd ios_distribution.p12)

**Sử dụng 2 file ios_distribution.p12 và ios_provisioning.mobileprovision trong dịch vụ build của phonegap là ta sẽ có được file ipa :+1:**