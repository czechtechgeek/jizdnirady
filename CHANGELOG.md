# Changelog

## 1.3.0 — 2026-12-02

### Přidáno
- **Rozbalení zastávek u přímých spojů v hlavním hledání** — klik na kartu spoje zobrazí
  všechny zastávky s časy (stejně jako to umí displej). `/api/next` teď vrací `trip`, `s1`, `s2`.
- Otevřený detail zůstane otevřený i po automatické obnově každých 30 s (drží se `trip` + `s1`).
- Karta otevřeného spoje je oranžově orámovaná.

## 1.2.0 — 2026-10-29

### Přidáno
- **Týdenní fond** v `commute.json` (`work_hours`): 42,5 h týdně, 30 min neplacený oběd, příjezd 6:10, páteční odjezd 11:45.
- Displej vyznačí zelenou značkou **„týden“** spoje z práce, které už dají dohromady týdenní fond; potřebný odjezd je i v patičce (Po–Čt 15:54).
- Pokud v nabídce žádný takový spoj není, přidá se první následující.
- V pátek se nabídka z práce omezí na odjezdy do 11:45 (kroužek) a značky se nezobrazují.

## 1.1.0 — 2026-10-29

### Přidáno
- Displej: **spojení z práce i po 15:00** — tři spoje před třetí a tři po ní (spoje po 15:00 mají štítek „po 15“).
- Displej: **4 varianty přes autobusové nádraží** (`from_work_via`), včetně dvou úseků a detailu zastávek obou spojů.
- Displej: nový režim **ČAS** — zvolíte hodinu a vidíte, co jede od té doby (`/api/display?at=16:00`), včetně variant přes autobusové nádraží.

## 1.0.1 — 2026-10-28

### Opraveno
- Navigace mezi hledáním a displejem: v aplikaci je odkaz **„Displej odjezdů →“**, na displeji **„hledat“** (v HA ingressu se cesty přepisují správně).

## 1.0.0 — 2026-10-28

První veřejné vydání.

### Přidáno
- Hledání spojení mezi dvěma zastávkami (GTFS IDOL), našeptávač, oblíbené trasy a historie hledání.
- Spojení s jedním přestupem (min. 3 minuty, max. 45 minut čekání) s cache na 5 minut.
- Displej `/display` pro tablet: režimy **TEĎ** a **PLÁN**, velké časy, detail zastávek po kliknutí, ranní nabídka „na 6“ s maximálně jedním spojem před cílem.
- Alternativní zastávka (`alt_home`) pro cestu přes autobusové nádraží.
- PWA: manifest, service worker, ikony, wake lock a celoobrazovkový režim.
- Home Assistant add-on (`addon/`, `repository.yaml`) s ingress a přímým portem 8099.
- Home Assistant balíček se senzory a automatizací (`homeassistant/`).
- Instalační skripty a systemd unit (`packaging/`).
- HTTP API `/api/stops`, `/api/next`, `/api/trip`, `/api/display`, `/api/favorites`, `/api/insights`, `/healthz`.
