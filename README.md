# hypotheekrente-api.nl

Website van HYPOTHEEKRENTE-API.NL in Blinqx-huisstijl, gehost op GitHub Pages (`CNAME`: hypotheekrente-api.nl).

| Bestand | Doel |
|---|---|
| `index.html` | Standalone pagina: één bestand, geen build-step, geen externe afhankelijkheden. Blinqx-iconen en -logo inline. |
| `og-image.png` | Deelafbeelding (1200×630) voor social media / Open Graph |
| `apple-touch-icon.png` | Icoon voor iOS/Android-homescreen en Organization-logo |
| `robots.txt` | Staat alle zoekmachines en AI-crawlers toe, verwijst naar sitemap |
| `sitemap.xml` | Sitemap voor zoekmachines |
| `llms.txt` | Samenvatting voor AI-assistenten (GEO) |
| `404.html` | Foutpagina |

SEO/GEO in `index.html`: title/description, canonical, Open Graph/Twitter, JSON-LD (Organization, WebSite, WebPage, ItemList van WebAPI's, FAQPage) en een FAQ-sectie.
Bij inhoudelijke wijzigingen: werk ook de FAQ-tekst in de JSON-LD, `llms.txt` en de datums (`dateModified`, "Laatst bijgewerkt", `sitemap.xml`) bij.

Kleuren (Blinqx-template): navy `#1D2632`, geel `#FFCD00`, lichtgeel `#FFF5CC`, grijsblauw `#CAD5E3`, teal `#6DA6B9`, roze `#E46F90`, oranje `#EA973E`.
Font: Metropolis (valt terug op Montserrat / systeemfont).
