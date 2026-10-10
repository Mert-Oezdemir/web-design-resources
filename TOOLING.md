# Araç ve bağımlılık seçimi

`manifests/` altında iki ayrı referans bağımlılık listesi bulunur. Bunlar bir uygulama veya tüm araçları birlikte kurma talimatı değildir.

- `creative.json`: React 19, React Three Fiber 9, Drei, Three.js, GSAP, Motion, Lenis, UI ve grafik kütüphaneleri.
- `react18-charts.json`: React 18 tabanlı Tremor ve Visx grubu.

Bir manifest kullanılacaksa hedef proje için `package.json` adıyla uyarlanabilir. React gruplarını tek projede karıştırmayın. Listeler sabit sürüm örnekleridir; güncel destek ve güvenlik durumunu yeniden kontrol edin.

## MCP

- [shadcn MCP](https://ui.shadcn.com/docs/mcp)
- [Figma MCP](https://help.figma.com/hc/en-us/articles/32132100833559)
- [Context7](https://github.com/upstash/context7)
- [21st MCP](https://21st.dev/mcp)

Resmi kurulum belgelerini izleyin. Kimlik doğrulama bilgilerini ortam değişkeni veya aracın güvenli kimlik bilgisi yönetimiyle sağlayın. API anahtarlarını veya kişisel MCP yapılandırmasını depoya eklemeyin.

## Şablonlar ve komponentler

Şablon deposunu hedef projeye göre seçin; veri tabanı, auth, ödeme ve sağlayıcı ayarlarını ayrı tamamlayın. Komponenti almadan önce lisansını ve gerekli bağımlılıklarını kontrol edin. Bir komponentin demo fotoğrafı veya fontu kodla aynı lisansa sahip olmayabilir.
