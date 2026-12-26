# Oxide-Servo

[Servo](https://servo.org) tarayıcı motorunu bir Rust uygulamasına gömme denemesi. Oxide tarayıcısı için Servo'nun uygun olup olmadığını görmek amacıyla hazırlandı.

> **Kaynak:** `src/main.rs`, Servo projesinin `servo` 0.9.0 paketindeki [`winit_minimal.rs`](https://github.com/servo/servo/blob/main/components/servo/examples/winit_minimal.rs) örneğinin değiştirilmemiş kopyasıdır. Kodun hakları Servo geliştiricilerine aittir.

## Ne yapıyor?

- `winit` ile bir pencere açar
- Servo'yu başlatıp pencereye bir `WebView` yerleştirir
- Servo'nun `twgl-tunnel` WebGL gösterisini yükler
- Fare tekerleğini ve pencere boyutu değişikliklerini sayfaya iletir

Adres çubuğu, sekme, tıklama ve klavye desteği yoktur. Açılan adres kodda sabittir.

## Derleme ve çalıştırma

Rust 1.85 ya da üstü (2024 edition) ve Servo'nun [derleme gereksinimleri](https://book.servo.org) gerekir.

```powershell
cargo run --release
```

Servo büyük bir bağımlılıktır; ilk derleme uzun sürer ve çok disk alanı kullanır.

## İlgili projeler

- `oxide`: WebView2 kullanan, günlük kullanıma yönelik sürüm
- `oxide-engine`: motoru da sıfırdan yazılmış sürüm

## Lisans

[Mozilla Public License 2.0](LICENSE), Servo'nun lisansıyla aynı.
