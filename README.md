<p align="center">
  <img src="res/logo-header.svg" alt="BideStek - Uzaktan Masaüstü Çözümünüz"><br>
  <a href="#raw-steps-to-build">Derleme</a> •
  <a href="#how-to-build-with-docker">Docker</a> •
  <a href="#file-structure">Yapı</a> •
  <a href="#snapshot">Anlık Görüntü</a><br>
  <b>BideStek - RustDesk'in Türkçe Fork'u</b>
</p>

> [!Caution]
> **Misuse Disclaimer:** <br>
> The developers of RustDesk do not condone or support any unethical or illegal use of this software. Misuse, such as unauthorized access, control or invasion of privacy, is strictly against our guidelines. The authors are not responsible for any misuse of the application.


BideStek - RustDesk'in Türkçe fork'u

Rust ile yazılmış başka bir uzaktan masaüstü çözümü. Hiçbir yapılandırma gerektirmeden çalışır. Verileriniz üzerinde tam kontrolünüz var, güvenlik endişesi yok. Kendi randevu/relay sunucunuzu kurabilir veya kendi randevu/relay sunucunuzu yazabilirsiniz.

![image](https://user-images.githubusercontent.com/71636191/171661982-430285f0-2e12-4b1d-9957-4a58e375304d.png)

BideStek herkesin katkısını bekler. Başlamak için [CONTRIBUTING.md](docs/CONTRIBUTING.md) dosyasına bakın.

[**SSS**](https://github.com/rustdesk/rustdesk/wiki/FAQ)

[**İKİLİ DOSYA İNDİR**](https://github.com/rustdesk/rustdesk/releases)

[**GECE YAPISI**](https://github.com/rustdesk/rustdesk/releases/tag/nightly)

[<img src="https://f-droid.org/badge/get-it-on.png"
    alt="Get it on F-Droid"
    height="80">](https://f-droid.org/en/packages/com.carriez.flutter_hbb)
[<img src="https://flathub.org/api/badge?svg&locale=en"
    alt="Get it on Flathub"
    height="80">](https://flathub.org/apps/com.rustdesk.RustDesk)

## Bağımlılıklar

Masaüstü sürümleri GUI için Flutter veya Sciter (kullanımdan kaldırıldı) kullanır, bu öğretici sadece Sciter içindir çünkü başlamak daha kolay ve dostçadır. Flutter sürümünü derlemek için [CI](https://github.com/rustdesk/rustdesk/blob/master/.github/workflows/flutter-build.yml) dosyamıza bakın.

Lütfen Sciter dinamik kütüphanesini kendiniz indirin.

[Windows](https://raw.githubusercontent.com/c-smile/sciter-sdk/master/bin.win/x64/sciter.dll) |
[Linux](https://raw.githubusercontent.com/c-smile/sciter-sdk/master/bin.lnx/x64/libsciter-gtk.so) |
[macOS](https://raw.githubusercontent.com/c-smile/sciter-sdk/master/bin.osx/libsciter.dylib)

## Derleme Adımları

- Rust geliştirme ortamınızı ve C++ derleme ortamınızı hazırlayın

- [vcpkg](https://github.com/microsoft/vcpkg) kurun ve `VCPKG_ROOT` ortam değişkenini doğru şekilde ayarlayın

  - Windows: vcpkg install libvpx:x64-windows-static libyuv:x64-windows-static opus:x64-windows-static aom:x64-windows-static
  - Linux/macOS: vcpkg install libvpx libyuv opus aom

- `cargo run` komutunu çalıştırın

## [Build](https://rustdesk.com/docs/en/dev/build/)

## Linux'ta Nasıl Derlenir

### Ubuntu 18 (Debian 10)

```sh
sudo apt install -y zip g++ gcc git curl wget nasm yasm libgtk-3-dev clang libxcb-randr0-dev libxdo-dev \
        libxfixes-dev libxcb-shape0-dev libxcb-xfixes0-dev libasound2-dev libpulse-dev cmake make \
        libclang-dev ninja-build libgstreamer1.0-dev libgstreamer-plugins-base1.0-dev libpam0g-dev
```

### openSUSE Tumbleweed

```sh
sudo zypper install gcc-c++ git curl wget nasm yasm gcc gtk3-devel clang libxcb-devel libXfixes-devel cmake alsa-lib-devel gstreamer-devel gstreamer-plugins-base-devel xdotool-devel pam-devel
```

### Fedora 28 (CentOS 8)

```sh
sudo yum -y install gcc-c++ git curl wget nasm yasm gcc gtk3-devel clang libxcb-devel libxdo-devel libXfixes-devel pulseaudio-libs-devel cmake alsa-lib-devel gstreamer1-devel gstreamer1-plugins-base-devel pam-devel
```

### Arch (Manjaro)

```sh
sudo pacman -Syu --needed unzip git cmake gcc curl wget yasm nasm zip make pkg-config clang gtk3 xdotool libxcb libxfixes alsa-lib pipewire
```

### Install vcpkg

```sh
git clone https://github.com/microsoft/vcpkg
cd vcpkg
git checkout 2023.04.15
cd ..
vcpkg/bootstrap-vcpkg.sh
export VCPKG_ROOT=$HOME/vcpkg
vcpkg/vcpkg install libvpx libyuv opus aom
```

### Fix libvpx (For Fedora)

```sh
cd vcpkg/buildtrees/libvpx/src
cd *
./configure
sed -i 's/CFLAGS+=-I/CFLAGS+=-fPIC -I/g' Makefile
sed -i 's/CXXFLAGS+=-I/CXXFLAGS+=-fPIC -I/g' Makefile
make
cp libvpx.a $HOME/vcpkg/installed/x64-linux/lib/
cd
```

### Build

```sh
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
source $HOME/.cargo/env
git clone --recurse-submodules https://github.com/rustdesk/rustdesk
cd rustdesk
mkdir -p target/debug
wget https://raw.githubusercontent.com/c-smile/sciter-sdk/master/bin.lnx/x64/libsciter-gtk.so
mv libsciter-gtk.so target/debug
VCPKG_ROOT=$HOME/vcpkg cargo run
```

## Docker ile Nasıl Derlenir

Depoyu klonlayarak ve Docker konteynerini oluşturarak başlayın:

```sh
git clone https://github.com/rustdesk/rustdesk
cd rustdesk
git submodule update --init --recursive
docker build -t "rustdesk-builder" .
```

Ardından, uygulamayı derlemek istediğinizde aşağıdaki komutu çalıştırın:

```sh
docker run --rm -it -v $PWD:/home/user/rustdesk -v rustdesk-git-cache:/home/user/.cargo/git -v rustdesk-registry-cache:/home/user/.cargo/registry -e PUID="$(id -u)" -e PGID="$(id -g)" rustdesk-builder
```

İlk derleme bağımlılıklar önbelleğe alınmadan önce daha uzun sürebilir, sonraki derlemeler daha hızlı olacaktır. Ayrıca, derleme komutuna farklı argümanlar belirtmek istiyorsanız, bunu `<OPTIONAL-ARGS>` konumunda komutun sonunda yapabilirsiniz. Örneğin, optimize edilmiş bir sürüm derlemek istiyorsanız, yukarıdaki komutu `--release` ile takip edersiniz. Ortaya çıkan çalıştırılabilir dosya sisteminizdeki target klasöründe bulunacak ve şu şekilde çalıştırılabilir:

```sh
target/debug/rustdesk
```

Veya, bir sürüm çalıştırılabilir dosyası çalıştırıyorsanız:

```sh
target/release/rustdesk
```

Bu komutları RustDesk deposunun kökünden çalıştırdığınızdan emin olun, aksi takdirde uygulama gerekli kaynakları bulamayabilir. Ayrıca, `install` veya `run` gibi diğer cargo alt komutlarının şu anda bu yöntemle desteklenmediğini unutmayın çünkü bunlar programı konteyner içinde değil ana bilgisayarda yükler veya çalıştırır.

## Dosya Yapısı

- **[libs/hbb_common](https://github.com/rustdesk/rustdesk/tree/master/libs/hbb_common)**: video codec, config, tcp/udp wrapper, protobuf, dosya transferi için fs fonksiyonları ve diğer yardımcı fonksiyonlar
- **[libs/scrap](https://github.com/rustdesk/rustdesk/tree/master/libs/scrap)**: ekran yakalama
- **[libs/enigo](https://github.com/rustdesk/rustdesk/tree/master/libs/enigo)**: platform özel klavye/fare kontrolü
- **[libs/clipboard](https://github.com/rustdesk/rustdesk/tree/master/libs/clipboard)**: Windows, Linux, macOS için dosya kopyalama ve yapıştırma uygulaması
- **[src/ui](https://github.com/rustdesk/rustdesk/tree/master/src/ui)**: eski Sciter UI (kullanımdan kaldırıldı)
- **[src/server](https://github.com/rustdesk/rustdesk/tree/master/src/server)**: ses/pano/giriş/video servisleri ve ağ bağlantıları
- **[src/client.rs](https://github.com/rustdesk/rustdesk/tree/master/src/client.rs)**: eş bağlantısı başlat
- **[src/rendezvous_mediator.rs](https://github.com/rustdesk/rustdesk/tree/master/src/rendezvous_mediator.rs)**: [rustdesk-server](https://github.com/rustdesk/rustdesk-server) ile iletişim kur, uzak doğrudan (TCP hole punching) veya relay bağlantısı için bekle
- **[src/platform](https://github.com/rustdesk/rustdesk/tree/master/src/platform)**: platform özel kod
- **[flutter](https://github.com/rustdesk/rustdesk/tree/master/flutter)**: masaüstü ve mobil için Flutter kodu
- **[flutter/web/js](https://github.com/rustdesk/rustdesk/tree/master/flutter/web/v1/js)**: Flutter web istemcisi için JavaScript

## Ekran Görüntüleri

![Bağlantı Yöneticisi](https://github.com/rustdesk/rustdesk/assets/28412477/db82d4e7-c4bc-4823-8e6f-6af7eadf7651)

![Windows PC'ye Bağlı](https://github.com/rustdesk/rustdesk/assets/28412477/9baa91e9-3362-4d06-aa1a-7518edcbd7ea)

![Dosya Transferi](https://github.com/rustdesk/rustdesk/assets/28412477/39511ad3-aa9a-4f8c-8947-1cce286a46ad)

![TCP Tünelleme](https://github.com/rustdesk/rustdesk/assets/28412477/78e8708f-e87e-4570-8373-1360033ea6c5)

