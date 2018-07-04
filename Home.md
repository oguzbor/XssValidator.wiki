Multi Thread mantığı ve dağıtık test koşumu ile XSS bulmanıza yardımcı olan bir projedir. Jmx uzantılı bu dosya Apache Jmeter projesidir ve Jmeter tool'u ile açmanız gerekmektedir. Apache Jmeter performans testleri için kullanılan, dağıtık test koşmaya ve test scripti geliştirmeye yarayan bir opensource tool olma özelliğinin yanı sıra bu tip xss arama, DB veri ekleme, Google da üst sıralara çıkma (SEO) gibi performans ve hız gerektiren tüm işlerde kullanılabilir. Projede 3 farklı noktaya dikkat etmek gerekiyor.

* Xss aratacağınız sitenin anasayfasına cookie setlemesi ve güvenlik cihazlarına hemen yakalanmaması için bir defa istek atıyoruz.
* Xss payloadlarını deneyeceğiniz search box url bilgisini ve patch'lerini düzgün yazmanız gerekiyor.
* Mutlaka Assertion response bilgisine bakmanız ve payload da yazdığınız alert yazsını test sonunda response bilgisinde görmeniz gerekmektedir.
* Eğer tüm test koşumu sonunda test çıktılarında payloadlardan yansıyan "alert" çıktısını gördüyseniz artık manuel şekilde XSS yapıp ekran görüntüsünü alabilirsiniz.

Apache Jmeter projelerinde dağıtık test koşumu yapabilirsiniz. 

Projenin amacı Xss testlerinde size performans kazandırmak. 

**Dağıtık test:** birden fazla ortamda aynı anda hedef siteye yapılabilecek bir saldırıda N kadar bilgisayar, N kadar Thread (user) ile BoTneT saldırısı muadili bir saldırı yapılabilir. 

![1](https://github.com/oguzbor/XssValidator/blob/master/ggg.PNG)

![2](https://github.com/oguzbor/XssValidator/blob/master/g2.PNG)

![3](https://github.com/oguzbor/XssValidator/blob/master/g3.PNG)

![4](https://github.com/oguzbor/XssValidator/blob/master/g4.PNG)

**Jmeter'ı indirmek aşağıdaki linkten yararlanabilirsiniz.**

# [Apache Jmeter Download](http://jmeter.apache.org/download_jmeter.cgi)
