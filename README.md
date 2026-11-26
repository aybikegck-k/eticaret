# React Native API Tabanlı E-Ticaret Uygulaması

Bu proje, Mobil Programlama dersi laboratuvar çalışması kapsamında **React Native**, **Expo**, **Expo Router** ve **Context API** kullanılarak geliştirilmiş üç sayfalı bir mobil e-ticaret uygulamasıdır.

## Uygulama Özellikleri

- **Ürün Listeleme ve Arama (`app/index.js`):** DummyJSON REST API (`https://dummyjson.com/products`) üzerinden ürünler asenkron (`fetch` + `async/await`) olarak çekilir ve `FlatList` ile listelenir. Arama çubuğu (`TextInput`) üzerinden canlı ürün araması yapılabilir ve sepetteki toplam ürün adedi anlık olarak takip edilebilir.
- **Yeniden Kullanılabilir Ürün Kartı (`components/UrunKarti.js`):** Her ürünün görseli, başlığı, fiyatı ve kullanıcı puanı (`rating`) props aracılığıyla kart bileşenine aktarılarak görüntülenir.
- **Dinamik Ürün Detay Sayfası (`app/urun/[id].js`):** Expo Router dinamik rota yapısı ve `useLocalSearchParams` Hook'u kullanılarak seçilen ürünün detay bilgilerine erişilir. API'den gelen indirim oranı (`discountPercentage`) hesaplanarak ürünün indirimli fiyatı gösterilir ve ürün sepete eklenebilir.
- **Global Sepet Yönetimi (`context/SepetContext.js` & `app/sepet.js`):** React Context API (`createContext`, `useContext`) ve özel `useSepet` Hook'u ile tüm ekranlar ortak sepet durumuna erişir. Sepet ekranında ürün adedi artırılabilir, azaltılabilir, ürün sepetten silinebilir ve toplam tutar dinamik olarak hesaplanır.

## Proje Klasör Yapısı

```text
eticaret/
├── app/
│   ├── _layout.js       # Stack navigasyon ve SepetProvider sarmalayıcısı
│   ├── index.js         # Ana sayfa (ürün listesi ve arama)
│   ├── sepet.js         # Sepet ekranı
│   └── urun/
│       └── [id].js      # Dinamik ürün detay ekranı
├── components/
│   └── UrunKarti.js     # Yeniden kullanılabilir ürün kartı bileşeni
├── context/
│   └── SepetContext.js  # Sepet state ve işlemlerini yöneten Context yapısı
├── app.json
└── package.json
```

## Kullanılan Teknolojiler

- **React Native & Expo** (JavaScript)
- **Expo Router** (Dosya tabanlı yönlendirme ve dinamik rotalar)
- **React Hooks** (`useState`, `useEffect`, `useContext`)
- **DummyJSON Products API**

## Kurulum ve Çalıştırma

```bash
npm install
npx expo start --go
```