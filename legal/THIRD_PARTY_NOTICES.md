# THIRD-PARTY AND COMPONENT NOTICES

Goulm incorpora componentes de terceros y bibliotecas del ecosistema Goulm.
Este documento lista los paquetes de Go y de frontend utilizados por el proyecto,
junto con sus respectivas licencias y atribuciones de autoría.

Fecha de actualización: 2026-11-23
Generado a partir de `go.mod`, `go.sum`, `goulm-gui/go.mod` y dependencias del sistema.

Todas las licencias aquí listadas son **permisivas** (MIT, Apache-2.0,
BSD, ISC) o de dominio público (Unlicense). Ninguna impone obligación
de liberar el código fuente propietario de Goulm.

---

## Componentes del Ecosistema Goulm (Bibliotecas Abiertas)

| Componente | Repositorio / Módulo | Licencia | Autor |
|------------|----------------------|----------|-------|
| [goulm-memory](https://github.com/LRGolden/goulm-memory) | [github.com/LRGolden/goulm-memory](https://github.com/LRGolden/goulm-memory) | MIT | Luis Rondón (LRGolden) |
| [goulm-search](https://github.com/LRGolden/goulm-search) | [github.com/LRGolden/goulm-search](https://github.com/LRGolden/goulm-search) | MIT | Luis Rondón (LRGolden) |

> **Goulm Memory**: Motor de memoria asociativa persistente, ledger de eventos y recall contextual
> en Go puro (stdlib, sin dependencias externas pesadas). Desarrollado por Luis Rondón y utilizado
> por Goulm como subsistema central de persistencia y contexto de ingeniería.

> **Goulm Search**: Motor de búsqueda web y recuperación de documentación técnica para agentes autónomos.
> Proporciona búsquedas sin API key (DuckDuckGo con fallback automático entre endpoints HTML y Lite),
> soporte de Brave Search, caché LRU en memoria con TTL y filtrado semántico por tipo de contenido
> (código, documentación, artículos). Desarrollado por Luis Rondón para el ecosistema Goulm.

---

## Dependencias Go — módulo principal (`github.com/LRGolden/goulm`)

### Directas

| Paquete | Versión | Licencia |
|---------|---------|----------|
| [github.com/LRGolden/goulm-memory](https://github.com/LRGolden/goulm-memory) | v0.1.0 | MIT |
| [github.com/LRGolden/goulm-search](https://github.com/LRGolden/goulm-search) | v0.1.0 | MIT |
| [github.com/atotto/clipboard](https://github.com/atotto/clipboard) | v0.1.4 | BSD-3-Clause |
| [github.com/charmbracelet/bubbles](https://github.com/charmbracelet/bubbles) | v1.0.0 | MIT |
| [github.com/charmbracelet/bubbletea](https://github.com/charmbracelet/bubbletea) | v1.3.10 | MIT |
| [github.com/charmbracelet/glamour](https://github.com/charmbracelet/glamour) | v1.0.0 | MIT |
| [github.com/charmbracelet/lipgloss](https://github.com/charmbracelet/lipgloss) | v1.1.1-0.20250404203927-76690c660834 | MIT |
| [github.com/sashabaranov/go-openai](https://github.com/sashabaranov/go-openai) | v1.41.2 | Apache-2.0 |
| [github.com/spf13/cobra](https://github.com/spf13/cobra) | v1.10.2 | Apache-2.0 |
| [github.com/spf13/viper](https://github.com/spf13/viper) | v1.21.0 | MIT |
| [github.com/yuin/goldmark](https://github.com/yuin/goldmark) | v1.7.17 | MIT |
| [golang.org/x/crypto](https://golang.org/x/crypto) | v0.51.0 | BSD-3-Clause |
| [golang.org/x/net](https://golang.org/x/net) | v0.55.0 | BSD-3-Clause |
| [gopkg.in/yaml.v3](https://gopkg.in/yaml.v3) | v3.0.1 | MIT AND Apache-2.0 |

### Indirectas

| Paquete | Versión | Licencia |
|---------|---------|----------|
| [github.com/alecthomas/chroma/v2](https://github.com/alecthomas/chroma) | v2.20.0 | MIT |
| [github.com/aymanbagabas/go-osc52/v2](https://github.com/aymanbagabas/go-osc52) | v2.0.1 | MIT |
| [github.com/aymerick/douceur](https://github.com/aymerick/douceur) | v0.2.0 | MIT |
| [github.com/charmbracelet/colorprofile](https://github.com/charmbracelet/colorprofile) | v0.4.1 | MIT |
| [github.com/charmbracelet/x/ansi](https://github.com/charmbracelet/x) | v0.11.6 | MIT |
| [github.com/charmbracelet/x/cellbuf](https://github.com/charmbracelet/x) | v0.0.15 | MIT |
| [github.com/charmbracelet/x/exp/slice](https://github.com/charmbracelet/x) | 2fdc97757edf | MIT |
| [github.com/charmbracelet/x/term](https://github.com/charmbracelet/x) | v0.2.2 | MIT |
| [github.com/clipperhouse/displaywidth](https://github.com/clipperhouse/displaywidth) | v0.9.0 | MIT |
| [github.com/clipperhouse/stringish](https://github.com/clipperhouse/stringish) | v0.1.1 | MIT |
| [github.com/clipperhouse/uax29/v2](https://github.com/clipperhouse/uax29) | v2.5.0 | MIT |
| [github.com/dlclark/regexp2](https://github.com/dlclark/regexp2) | v1.11.5 | MIT |
| [github.com/erikgeiser/coninput](https://github.com/erikgeiser/coninput) | 1c3628e74d0f | MIT |
| [github.com/fsnotify/fsnotify](https://github.com/fsnotify/fsnotify) | v1.9.0 | BSD-3-Clause |
| [github.com/go-viper/mapstructure/v2](https://github.com/go-viper/mapstructure) | v2.4.0 | MIT |
| [github.com/gorilla/css](https://github.com/gorilla/css) | v1.0.1 | BSD-3-Clause |
| [github.com/inconshreveable/mousetrap](https://github.com/inconshreveable/mousetrap) | v1.1.0 | Apache-2.0 |
| [github.com/lucasb-eyer/go-colorful](https://github.com/lucasb-eyer/go-colorful) | v1.3.0 | MIT |
| [github.com/mattn/go-isatty](https://github.com/mattn/go-isatty) | v0.0.20 | MIT |
| [github.com/mattn/go-localereader](https://github.com/mattn/go-localereader) | v0.0.1 | MIT |
| [github.com/mattn/go-runewidth](https://github.com/mattn/go-runewidth) | v0.0.19 | MIT |
| [github.com/microcosm-cc/bluemonday](https://github.com/microcosm-cc/bluemonday) | v1.0.27 | BSD-3-Clause |
| [github.com/muesli/ansi](https://github.com/muesli/ansi) | 276c6243b2f6 | MIT |
| [github.com/muesli/cancelreader](https://github.com/muesli/cancelreader) | v0.2.2 | MIT |
| [github.com/muesli/reflow](https://github.com/muesli/reflow) | v0.3.0 | MIT |
| [github.com/muesli/termenv](https://github.com/muesli/termenv) | v0.16.0 | MIT |
| [github.com/pelletier/go-toml/v2](https://github.com/pelletier/go-toml) | v2.2.4 | MIT |
| [github.com/rivo/uniseg](https://github.com/rivo/uniseg) | v0.4.7 | MIT |
| [github.com/sagikazarmark/locafero](https://github.com/sagikazarmark/locafero) | v0.11.0 | MIT |
| [github.com/sourcegraph/conc](https://github.com/sourcegraph/conc) | 5f936abd7ae8 | MIT |
| [github.com/spf13/afero](https://github.com/spf13/afero) | v1.15.0 | Apache-2.0 |
| [github.com/spf13/cast](https://github.com/spf13/cast) | v1.10.0 | MIT |
| [github.com/spf13/pflag](https://github.com/spf13/pflag) | v1.0.10 | BSD-3-Clause |
| [github.com/subosito/gotenv](https://github.com/subosito/gotenv) | v1.6.0 | MIT |
| [github.com/xo/terminfo](https://github.com/xo/terminfo) | abceb7e1c41e | MIT |
| [github.com/yuin/goldmark-emoji](https://github.com/yuin/goldmark) | v1.0.6 | MIT |
| golang.org/x/sys | v0.45.0 | BSD-3-Clause |
| golang.org/x/term | v0.43.0 | BSD-3-Clause |
| golang.org/x/text | v0.39.0 | BSD-3-Clause |

---

## Dependencias Go — GUI (`github.com/LRGolden/goulm-gui`, Wails)

### Directa

| Paquete | Versión | Licencia |
|---------|---------|----------|
| [github.com/wailsapp/wails/v2](https://github.com/wailsapp/wails) | v2.13.0 | MIT |

### Indirectas

| Paquete | Versión | Licencia |
|---------|---------|----------|
| [git.sr.ht/~jackmordaunt/go-toast/v2](https://git.sr.ht/~jackmordaunt/go-toast) | v2.0.3 | Unlicense OR MIT |
| [github.com/bep/debounce](https://github.com/bep/debounce) | v1.2.1 | MIT |
| [github.com/go-ole/go-ole](https://github.com/go-ole/go-ole) | v1.3.0 | MIT |
| [github.com/godbus/dbus/v5](https://github.com/godbus/dbus) | v5.1.0 | BSD-2-Clause |
| [github.com/google/uuid](https://github.com/google/uuid) | v1.6.0 | BSD-3-Clause |
| [github.com/gorilla/websocket](https://github.com/gorilla/websocket) | v1.5.3 | BSD-2-Clause |
| [github.com/jchv/go-winloader](https://github.com/jchv/go-winloader) | 715c2860da7e | ISC |
| [github.com/labstack/echo/v4](https://github.com/labstack/echo) | v4.13.3 | MIT |
| [github.com/labstack/gommon](https://github.com/labstack/gommon) | v0.4.2 | MIT |
| [github.com/leaanthony/go-ansi-parser](https://github.com/leaanthony/go-ansi-parser) | v1.6.1 | MIT |
| [github.com/leaanthony/gosod](https://github.com/leaanthony/gosod) | v1.0.4 | MIT |
| [github.com/leaanthony/slicer](https://github.com/leaanthony/slicer) | v1.6.0 | MIT |
| [github.com/leaanthony/u](https://github.com/leaanthony/u) | v1.1.1 | MIT |
| [github.com/mattn/go-colorable](https://github.com/mattn/go-colorable) | v0.1.13 | MIT |
| [github.com/pkg/browser](https://github.com/pkg/browser) | 5ac0b6a4141c | MIT |
| [github.com/pkg/errors](https://github.com/pkg/errors) | v0.9.1 | BSD-2-Clause |
| [github.com/samber/lo](https://github.com/samber/lo) | v1.49.1 | MIT |
| [github.com/tkrajina/go-reflector](https://github.com/tkrajina/go-reflector) | v0.5.8 | Apache-2.0 |
| [github.com/valyala/bytebufferpool](https://github.com/valyala/bytebufferpool) | v1.0.0 | MIT |
| [github.com/valyala/fasttemplate](https://github.com/valyala/fasttemplate) | v1.2.2 | MIT |
| [github.com/wailsapp/go-webview2](https://github.com/wailsapp/go-webview2) | v1.0.22 | MIT |
| [github.com/wailsapp/mimetype](https://github.com/wailsapp/mimetype) | v1.4.1 | MIT |
| [go.yaml.in/yaml/v3](https://go.yaml.in/yaml/v3) | v3.0.4 | MIT AND Apache-2.0 |
| golang.org/x/crypto | v0.51.0 | BSD-3-Clause |
| golang.org/x/net | v0.55.0 | BSD-3-Clause |
| golang.org/x/sys | v0.45.0 | BSD-3-Clause |
| golang.org/x/text | v0.39.0 | BSD-3-Clause |

---

## Dependencias de frontend (npm, GUI)

| Paquete | Versión | Licencia |
|---------|---------|----------|
| react | ^19.1.0 | MIT |
| react-dom | ^19.1.0 | MIT |
| react-markdown | ^10.1.0 | MIT |
| rehype-highlight | ^7.0.2 | MIT |
| @types/react | ^19.1.0 | MIT |
| @types/react-dom | ^19.1.0 | MIT |
| @vitejs/plugin-react | ^5.0.0 | MIT |
| typescript | ^5.6.3 | Apache-2.0 |
| vite | ^7.0.0 | MIT |

---

## Fuentes tipográficas

| Fuente | Licencia |
|--------|----------|
| Nunito (woff2) | SIL Open Font License 1.1 (ver `goulm-gui/frontend/src/assets/fonts/OFL.txt`) |

---

## Notas legales

Las licencias permisivas (MIT, Apache-2.0, BSD, ISC) y el dominio
público (Unlicense) no restringen el uso privado o comercial de Goulm,
ni obligan a divulgar el código fuente del proyecto. Para los paquetes
con licencia **Apache-2.0** se requiere conservar el aviso de
atribución original; dichos avisos permanecen intactos en los binarios
y fuentes correspondientes.
