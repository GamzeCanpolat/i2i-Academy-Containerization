# Docker ile Containerization

## Proje Hakkında

Bu proje, **i2i Academy Containerization** ödevi kapsamında geliştirilmiştir.

Proje kapsamında Docker ve Docker Compose kullanılarak basit bir statik web sayfası oluşturulmuş ve Nginx container'ı içerisinde çalıştırılmıştır. Uygulama hem yerel ortamda hem de Cloud Virtual Machine (VM) üzerinde başarıyla çalıştırılmıştır.

---

## Projenin Amacı

Bu projenin amacı, Docker teknolojisini kullanarak bir web uygulamasını container içerisinde çalıştırmak, Docker Compose kullanımını öğrenmek ve aynı uygulamayı farklı ortamlarda sorunsuz şekilde çalıştırabilmektir.

---

## Kullanılan Teknolojiler

- Docker
- Docker Compose
- Nginx
- HTML

---

## Proje Yapısı

```
Containerization/
│
├── index.html
├── docker-compose.yml
├── README.md
└── .gitignore
```

---

## Özellikler

- Docker ile container oluşturma
- Docker Compose kullanımı
- Nginx web sunucusu kullanımı
- Statik web sayfası yayınlama
- Yerel ortamda çalıştırma
- Cloud VM üzerinde çalıştırma

---

## Kurulum ve Çalıştırma

Container'ı başlatmak için:

```bash
docker compose up -d
```

Container'ı durdurmak için:

```bash
docker compose down
```

Web sayfasına aşağıdaki adres üzerinden erişebilirsiniz:

```
http://localhost:8080
```

---

## Çalışma Mantığı

1. `index.html` dosyası oluşturuldu.
2. `docker-compose.yml` dosyası hazırlandı.
3. Docker Compose ile Nginx container'ı oluşturuldu.
4. Web sayfası Docker container'ı içerisinde çalıştırıldı.
5. Aynı yapı Cloud Virtual Machine üzerinde tekrar çalıştırılarak doğrulandı.

---

## Sonuç

Bu proje kapsamında Docker ve Docker Compose kullanılarak statik bir web uygulaması başarıyla container içerisinde çalıştırılmıştır. Uygulamanın hem yerel ortamda hem de Cloud VM üzerinde sorunsuz şekilde çalıştığı doğrulanmıştır.

---

## Geliştirici

**Gamze Canpolat**

Bilgisayar Mühendisliği Öğrencisi