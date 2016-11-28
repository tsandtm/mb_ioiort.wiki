Welcome to the mb_ioiort wiki!

## Hướng dẫn publish apk

### Chạy các đoạn code theo thứ tự sau để biến source code thành apk

    $ cordova build --release android
đoạn code này sẽ tạo ra 1 file unsigned apk, quá trình build được chỉnh dựa vào file `config.xml` nếu muốn chỉnh quá trình build thì hãy chỉnh trong file đó, đọc [config.xml doc](http://cordova.apache.org/docs/en/latest/config_ref/index.html) để biết thêm

cái file unsigned apk được tạo ra sẽ nằm trong `platforms/android/build/outputs/apk`, apk hiện tại chưa được ký, quá trình tiếp theo là ký tên vào apk đó

đầu tiên cần tạo ra key để ký, sử dụng `keytool` để tạo, `keytool` được có sẵn trong jdk nếu như không tìm thấy thì tham khảo [installation guide mục nhỏ Window note on java, Ant, Android](https://ionicframework.com/docs/guide/installation.html)

    $  keytool -genkey -v -keystore my-release-key.keystore -alias alias_name -keyalg RSA -keysize 2048 -validity 10000

đầu tiên nó sẽ thông báo kêu tạo password cho keystore, và sau đó cứ trả lồi các câu hỏi là xong, và kết quả cuối là sẽ có 1 file tên là `my-release-key.keystore` được tạo ra trong thư mục hiện hành

**ghi chú:** cần phải giữ file này cẩn thận, nếu mất nó thì sẽ không đăng update lên app được

để ký tên thì cần phải chạy `jarsigner` cũng có sẵn trong jdk

    $ jarsigner -verbose -sigalg SHA1withRSA -digestalg SHA1 -keystore my-release-key.keystore HelloWorld-release-unsigned.apk alias_name

cuối cùng ta sẽ chạy `zipalign` có thể được tìm thấy trong `/path/to/Android/sdk/build-tools/VERSION/zipalign`

    $ zipalign -v 4 HelloWorld-release-unsigned.apk HelloWorld.apk

kết quả là ta sẽ có 1 file HelloWorld.apk và sử dụng file đó để up lên google play hoặc bỏ vào máy cài