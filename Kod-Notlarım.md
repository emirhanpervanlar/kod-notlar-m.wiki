
[# NotificationHelper.cs](https://github.com/emirhanpervanlar/kod-notlar-m/blob/master/NotificationHelper.cs)

Bildirim sistemimde dinamik başlık ve mesajlar oluşturmak için kullandığım basit bir replace kod parçacığıdır.

[# LocationRequestPermission.java](https://github.com/emirhanpervanlar/kod-notlar-m/blob/master/LocationRequestPermission.java)

Üzerinde çalıştığım bir projede konum işlemlerine sıklıkla başvurmaktayım bu yüzden konum izninin kesinlikle verilmiş olması gerekmektedir. Bu kod parçacığı uygulama açıldığında konum iznini kontrol etmektedir ve kullanıcıyı uyarmaktadır. Uyarı reddedilirse uygulama otomatik olarak kapatılmaktadır.

[# LoggingHelper.cs](https://github.com/emirhanpervanlar/kod-notlar-m/blob/master/LoggingHelper.cs)

Projeniz içerisinde oluşacak hataları try-catch yardımıyla yakalamanız ve kayıt altında tutmanız için oluşturulmuş yardımcı bir sınıftır. C# veya .Net projelerinde kullanılabilir. Kodun düzgün çalışması için projenizin ana dosyasında "Logs" adında bir klasör yer almaktadır. Örnek kullanım kodu :

`try{ 
// Kodunuz
} catch (Exception e){`

`LoggingHelper.LogException(this.ControllerContext.RouteData.Values["controller"].ToString()+" -> "+this.ControllerContext.RouteData.Values["action"].ToString(), "Mobil Home'da Hata Oluştu !", e.ToString());`
               
 `return JToken.Parse(@"{ error: true,msg:'Bilinmeyen bir hata gerçekleşti !'}");`
            
`}`

[# locationHelper.js](https://github.com/emirhanpervanlar/kod-notlar-m/blob/master/locationHelper.js)

Verilen iki konum arasındaki mesafeyi hesaplamamızı sağlayan basit kod parçaçığı

[# React-Native-TextInput-Float-Mask.js](https://github.com/emirhanpervanlar/kod-notlar-m/blob/master/React-Native-TextInput-Float-Mask.js)

React Native içerisinde kullanılan inputların decimal karakterlere göre maskelenmesine yardımcı olan bu kod parçacığı size kütüphanesiz bir şekilde kolay bir yoldan çözüm sağlamaktadır. Özel karakter kontrolü yaptığı için sadece "," karakterine izin verilmektedir.

[# Ajax SearchBox Example.html](https://github.com/emirhanpervanlar/kod-notlar-m/blob/master/Ajax%20SearchBox%20Example.html)

Klavye de basılan tuşa karşılık apiden veri alıp listeye dolduruyor. Listeden seçilen itemin detaylarını apiden alıp belirli bir alana parse ediyor.