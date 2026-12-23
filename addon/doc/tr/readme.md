# Genesis - NVDA Eklenti Proje Oluşturucu

* **Yazar:** Edilberto Fonseca <edilberto.fonseca@outlook.com>
* **Lisans:** [GPL 2](https://www.gnu.org/licenses/gpl-2.0.html)
* **Sürüm:** 2026.1.1

## Açıklama

Genesis, NVDA eklenti projelerinin oluşturulmasını kolaylaştırmak için tasarlanmış bir NVDA eklentisidir.

Geliştiricilerin ilk proje meta verilerini tanımlamasına ve yeni bir eklenti geliştirmeye başlamak için gereken yapıyı otomatik olarak oluşturmasına olanak tanıyan, tamamen erişilebilir bir grafik arayüz sağlar.

İsteğe bağlı olarak Genesis, resmi NVDA topluluk şablonunu kullanarak uzak bir GitHub deposu oluşturabilir. Bu seçenek etkinleştirildiğinde proje otomatik olarak yeni oluşturulan havuza da yayınlanabilir.

Oluşturulan proje yapısı resmi NVDA topluluk eklenti şablonuna dayanmaktadır:

[https://github.com/nvaccess/addonTemplate](https://github.com/nvaccess/addonTemplate)

## Ana Özellikler

* Sezgisel ve erişilebilir grafik arayüz.
* İlk eklenti proje yapısının otomatik olarak oluşturulması.
* Temel proje meta verilerinin otomatik olarak doldurulması.
* Belgeler ve yerelleştirme klasörlerini ekleme seçeneği.
* Resmi NVDA deposunu klonlama seçeneği.
* Depo oluşturma ve yayınlama için isteğe bağlı GitHub entegrasyonu.
* NVDA'daki özel ayarlar paneli.
* GitHub erişim belirteçlerinin Windows Kimlik Bilgisi Yöneticisi aracılığıyla güvenli bir şekilde depolanması.

## Hedef Kitle

Genesis'in amacı şudur:

* İlk NVDA eklentisini oluşturmak isteyen yeni başlayanlar.
* Yeni projelerin ilk kurulumunu hızlandırmak isteyen deneyimli geliştiriciler.

## Gereksinimler

### Genesis'i Kullanmak

Hiçbir harici yazılıma veya araca gerek yoktur. Eklenti doğrudan NVDA'da çalışır.

### Oluşturulan Eklentiyi Geliştirmek İçin

Aşağıdaki araçlar önerilir:

* **Python 3.13:** 64 bit sürüm önerilir.
  [https://www.python.org/downloads/windows/](https://www.python.org/downloads/windows/)

* **Git:** Depo işlemleri için gereklidir.
  [https://git-scm.com/](https://git-scm.com/)

* **SCons 4.5.2 veya üzeri:** Otomasyon aracı oluşturun.

  ``` bash
  pip install scons
  ''''

* **GNU Gettext:** Çeviri dosyalarını derlemek için gereklidir.
  [https://gnuwin32.sourceforge.net/downlinks/gettext.php](https://gnuwin32.sourceforge.net/downlinks/gettext.php)

* **Markdown 3.3.0 veya üzeri:** Belgelerle ilgili özellikler için isteğe bağlı bağımlılık.

  ``` bash
  pip install markdown
  ''''

## GitHub Entegrasyonu

GitHub entegrasyonu isteğe bağlıdır. Etkinleştirildiğinde Genesis şunları yapabilir:

* Resmi NVDA eklenti şablonunu kullanarak yeni bir uzak depo oluşturun.
* Yeni oluşturulan depoyu seçilen hedef klasöre kopyalayın.
* Eklenti proje yapısını oluşturun.
* Yapılandırma dosyalarını ve proje meta verilerini doldurun.
* Oluşturulan değişiklikleri kaydedin ve uzak depoya gönderin.

Uzaktan yayınlama, aşağıdakiler altında yapılandırılan ayarlara bağlıdır:

**`NVDA > Tercihler > Ayarlar > Genesis`**

Bu bölüm GitHub yayınlamayı etkinleştirmenize veya devre dışı bırakmanıza ve GitHub kullanıcısı veya kuruluş olabilecek depo sahibini yapılandırmanıza olanak tanır.

Ayrıca havuzun genel mi yoksa özel mi olacağını seçerek depo görünürlüğünü yapılandırabilirsiniz.

GitHub yayınlama devre dışı bırakıldığında:

* Kimlik doğrulama istenmez.
* GitHub'da hiçbir depo oluşturulmaz veya değiştirilmez.
* Proje yalnızca yerel olarak oluşturulur.

## GitHub Kimlik Doğrulaması

GitHub'da depolar oluşturmak ve yayınlamak için Genesis, Kişisel Erişim Simgesini (PAT) kullanır.

**GitHub'da depoların yayınlanmasına izin ver** etkinleştirildiğinde, Genesis, Windows Kimlik Bilgisi Yöneticisi'nde bir belirtecin zaten depolanıp depolanmadığını kontrol eder.

Hiçbir belirteç kayıtlı değilse, proje oluşturmaya devam etmeden önce kimlik bilgilerinizi girip doğrulayabilmeniz için bir kimlik doğrulama iletişim kutusu görüntülenir.

Başarılı doğrulamanın ardından belirteç **Windows Kimlik Bilgisi Yöneticisi**'nde depolanır. NVDA ayarlarına kaydedilmez veya oluşturulan proje dosyalarına dahil edilmez.

Bir belirteç zaten depolanmışsa, Genesis, oluşturma ve yayınlama süreci sırasında yeniden kimlik doğrulama talebinde bulunmadan otomatik olarak onu alır.

### GitHub Tokenı Nasıl Oluşturulur

1. GitHub belirteci ayarları sayfasını açın:
   [https://github.com/settings/tokens](https://github.com/settings/tokens)

2. Uygun jeton türünü seçin:
   * **Ayrıntılı kişisel erişim belirteçleri:** Belirli izinleri yapılandırmanıza ve seçilen kod depolarına erişimi kısıtlamanıza olanak tanır.
   * **Jetonlar (klasik):** Daha geniş bir izin modeli kullanın.

3. Belirteci tanımlamak için bir ad girin.
4. İstediğiniz son kullanma süresini yapılandırın.
5. Kod depoları oluşturmak ve yayınlamak için gereken izinleri verin.
6. Belirteci oluşturun ve değerini kopyalayın.
7. Genesis tarafından görüntülenen kimlik doğrulama iletişim kutusuna belirteci girin.

**Önemli:** Gerekli izinler jeton türüne ve gerçekleştirilen işlemlere bağlıdır. Belirteç, depo oluşturulmasına ve dosyaların GitHub'da yayınlanmasına izin vermelidir.

### Jeton Güvenliği

* Belirteç Windows Kimlik Bilgisi Yöneticisi'nde depolanır.
* Genesis, belirteci NVDA ayarlarında kaydetmez.
* Belirteç, oluşturulan proje dosyalarına dahil edilmez.
* Belirteç, eklenti tarafından yalnızca GitHub işlemleri için gerektiğinde alınır.
* Belirteç, GitHub hesap ayarlarınız aracılığıyla istediğiniz zaman iptal edilebilir.

## Kurulum

### Eklenti Mağazası aracılığıyla

1. NVDA'yı açın.
2. **Araçlar > Eklenti Mağazası**'na gidin.
3. **Mağaza'daki Eklentiler** sekmesini açın.
4. **Genesis**'i arayın.
5. Eklentiyi seçin ve **Yükle**'yi seçin.
6. İstenirse NVDA'yı yeniden başlatın.

### Manuel Kurulum

1. Resmi Genesis deposunu ziyaret edin:
   [https://github.com/EdilbertoFonseca/genesis](https://github.com/EdilbertoFonseca/genesis)

2. *Releases* bölümünden `genesis.nvda-addon` dosyasını indirin.

3. İndirilen dosyayı bulun ve kurulumu başlatmak için Enter tuşuna basın.

4. NVDA tarafından sağlanan talimatları izleyin.

5. Gerekirse NVDA'yı yeniden başlatın.

## Teknik Özellikler

* Resmi NVDA eklenti şablonunu temel olarak kullanır.
* Resmi yapı sistemiyle uyumlu projeler üretir.
* Kimlik doğrulama gerektirmeden yerel proje oluşturmayı destekler.
* İsteğe bağlı GitHub entegrasyonu sağlar.
* Proje meta verilerini otomatik olarak "buildVars.py" dosyasına uygular.
* GitHub erişim belirteçlerini güvenli bir şekilde depolamak için Windows Kimlik Bilgisi Yöneticisini kullanır.
* Proje yapısını resmi şablon kurallarına göre düzenler.

## Klavye Kısayolları

| Shortcut        | Action                               |
| --------------- | ------------------------------------ |
| NVDA+Alt+G      | Opens Genesis.                       |
| Alt+G           | Generates a new project.             |
| Alt+K           | Opens token management               |
| Alt+L           | Clears all fields.                   |
| Alt+N           | Clones the official NVDA repository. |
| Alt+S           | Opens settings                       |
| Alt+A or escape | Closes Genesis.                      |

## Çeviri

Bu eklentinin çevirileri [Crowdin'deki NVDA Eklentileri projesi](https://crowdin.com/project/nvdaaddons) aracılığıyla yönetilmektedir.

Çeviriye katkıda bulunmak için:

1. Bir Crowdin hesabı oluşturun.
2. Gerekirse uygun dil için ekibe katılın.
3. Mevcut arayüzü ve belge dizgelerini doğrudan Crowdin'de çevirin.

Poedit'i ayrıca ".po" ve ".xliff" dosyalarıyla yerel olarak çalışmak için de kullanabilirsiniz.

Tamamlanan çeviriler, yerelleştirme iş akışı aracılığıyla eklenti deposuyla senkronize edilir.

Sorularınız veya yardım için [NVDA çevirileri posta listesine](https://groups.io/g/nvda-translations) katılın.
