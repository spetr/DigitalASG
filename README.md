<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/logo-horizontal-dark.svg">
  <img alt="DigitalData" width="188" src="assets/logo-horizontal.svg">
</picture>

# DigitalASG 0.42

**Příručka správce pro Linux x86-64** · [Příručka v PDF](https://github.com/spetr/DigitalASG/blob/main/DigitalASG-0.42.pdf)

DigitalASG přijímá spojení od klientů, kontroluje provoz a předává ho cílovým serverům. Bránu spravujete jako `root` v konzoli `dasg-ctl`. Příručka popisuje zkušební sestavení 0.42.

### První web za bránou

1. [Nainstalujte balíček](#instalace-a-spuštění-brány) a [spusťte konzoli](#první-spuštění-konzole).
2. [Nastavte HTTPS](#první-web-s-https) pro jeden web a jeden cílový server.
3. [Ověřte nasazení](#stav-služeb-a-diagnostika-https) a vyzkoušejte web ze sítě klientů.

### Co chcete udělat?

| Úkol | Postup |
| --- | --- |
| Změnit konfiguraci | [Práce v konzoli](#práce-v-konzoli-dasg-ctl) · [Úprava návrhu](#prohlížení-a-úpravy-návrhu-konfigurace) · [Kontrola a nasazení](#kontrola-a-nasazení-změn-konfigurace) · [Automatický návrat](#změna-konfigurace-s-automatickým-návratem) |
| Vrátit změnu nebo obnovit bránu | [Návrat k revizi](#návrat-ke-starší-revizi-konfigurace) · [Záloha a obnova](#záloha-a-obnova-brány) |
| Nastavit službu | [Jak brána funguje](#jak-brána-zpracuje-spojení) · [IP adresa](#virtuální-ip-adresa-a-služby-na-ní) · [Cílový server](#cílový-server-a-šifrování-spojení-k-němu) · [Certifikáty](#import-výměna-a-vydání-certifikátu) |
| Řídit provoz | [Web](#směrování-webu-a-přesměrování-na-https) · [API](#ochrana-api-podle-specifikace-openapi) · [Pošta](#směrování-pošty-a-přístup-ke-schránkám) · [TCP a UDP](#předávání-spojení-tcp-a-datagramů-udp) · [Přihlášení](#společná-blokace-přihlášení-napříč-službami) |
| Chránit služby | [Profily](#výběr-pravidel-v-profilu-ochrany) · [Aktualizace ochran](#odběr-aktualizací-a-odesílání-událostí) · [Filtr XDP](#zapnutí-síťového-filtru-xdp) |
| Propojit více bran | [Založení clusteru](#založení-a-rozšíření-clusteru) · [Kontrola členů](#stav-clusteru-a-sdílení-dat-mezi-branami) · [Údržba](#údržba-uzlů-a-obnova-clusteru-při-ztrátě-kvóra) · [Směrování](#směrování-provozu-mezi-více-branami) |

[Rejstřík nastavení podle názvů v konzoli](#rejstřík-voleb)

### Když něco nefunguje

- [Web po změně neodpovídá](#stav-služeb-a-diagnostika-https) nebo [jeden server nedostává požadavky](#proč-web02-nepřijímá-provoz).
- [Přihlášení je blokované](#jak-zjistit-příčinu-blokace-přihlášení) nebo [brána odmítá další spojení](#časová-omezení-přístupu-a-limity-spojení).
- [Pravidlo se neuplatnilo](#jak-ověřit-které-ochrany-služba-používá) nebo [požadavek míří na jiný server](#jak-ověřit-směrování-a-pravidla-bez-odeslání-dat).
- [XDP zahazuje pakety](#jak-zjistit-proč-xdp-zahazuje-pakety) · [Měření provozu](#měření-provozu-a-zahozených-paketů-v-xdp) · [Zdroje provozu](#které-zdrojové-adresy-posílají-nejvíc-paketů) · [Nefunguje předávání TCP](#když-nefunguje-předávání-tcp-mezi-branami).

## Instalace a spuštění brány

Vyberte soubor pro svůj systém. Zkušební balíčky 0.42 pro Linux x86-64 zatím nejsou podepsané. Ověřte původ balíčku i kontrolního součtu. V příkazové řádce Linuxu porovnejte výstup `sha256sum <soubor>` s řádkem v `SHA256SUMS` pro stejné sestavení. Při neshodě instalaci zastavte.

| Systém | Soubor |
| --- | --- |
| RHEL 9 / AlmaLinux 9 | `digitalasg-gateway-0.42.el9.x86_64.rpm` |
| RHEL 10 / AlmaLinux 10 | `digitalasg-gateway-0.42.el10.x86_64.rpm` |
| Debian 13 | `digitalasg-gateway_0.42_debian13_amd64.deb` |
| Alpine Linux 3.25 | `digitalasg-gateway-0.42-alpine3.25.x86_64.apk` |

### RHEL, AlmaLinux a Debian

Jako `root` nainstalujte balíček příkazem `dnf install <cesta-k-rpm>` na RHEL a AlmaLinuxu nebo `apt install <cesta-k-deb>` na Debianu. Uveďte úplnou cestu k souboru. Pak spusťte službu a ověřte, že poslední příkaz vypíše `active`.

```sh
systemd-sysusers dasg-agent.conf
systemctl daemon-reload
systemctl enable --now dasg-agent
systemctl is-active dasg-agent
```

### Alpine Linux s OpenRC

Na čistém systému spusťte jako `root` v adresáři s ověřeným APK následující příkazy. Poslední má ukázat stav `started`.

```sh
apk add ca-certificates openrc iproute2 libgcc libbpf libcap-utils
apk add --no-network --allow-untrusted ./digitalasg-gateway-0.42-alpine3.25.x86_64.apk
addgroup -S dasg
adduser -S -D -H -h /var/lib/dasg -s /sbin/nologin -G dasg dasg
rc-update add dasg-agent default
rc-service dasg-agent start
rc-service dasg-agent status
```

[Obsah](#digitalasg-042) · [Rejstřík voleb](#rejstřík-voleb)

## První spuštění konzole

V příkazové řádce Linuxu spusťte jako `root` příkaz `dasg-ctl`. Až se objeví výzva `dasg>`, zadejte `show status`.

### Má už uzel vlastní konfiguraci?

Pokud ve výpisu vidíte `initialized: false`, vyberte **jen jeden** postup.

- **Nová samostatná brána** – zadejte `request system initialize node asg01`. Místo `asg01` zvolte jméno uzlu. V `show status` ověřte `initialized: true`, jméno a revizi `0`.
- **Další člen clusteru** – použijte [pozvánku](#založení-a-rozšíření-clusteru) na prázdném uzlu.
- **Náhrada původní brány** – na prázdném uzlu [obnovte zálohu](#záloha-a-obnova-brány).

Při `initialized: true` už má uzel vlastní konfiguraci. Prohlédněte si ji příkazem `show configuration`.

### Jak poznat režim konzole

**Uvnitř konzole** pište příkazy bez `dasg-ctl`. Výzvu na začátku řádku neopisujte.

| Výzva konzole | Kde jste a co můžete udělat |
| --- | --- |
| `dasg>` | V provozním režimu čtete stav služeb a uloženou konfiguraci. Příkaz `configure` otevře editor s vaším vlastním návrhem. |
| `dasg#` | V editoru měníte návrh. Příkaz `show` zobrazí jeho obsah. Příkaz `run show status` zobrazí stav běžící brány, ať jste v kterékoli části návrhu. |

Příkaz `exit` nebo `quit` vás z editoru vrátí do provozního režimu. Před odchodem změny [uložte](#kontrola-a-nasazení-změn-konfigurace) nebo zahoďte příkazem `discard`. Na výzvě `dasg>` příkaz `exit` konzoli zavře.

### Jak se podívat na stav bez otevření konzole

Pro jednorázový dotaz zadejte přímo v příkazové řádce Linuxu celý příkaz včetně jména programu.

```sh
dasg-ctl show status
```

Verzi klienta vypíše `dasg-ctl --version`. Volba `--socket <cesta>` před příkazem změní cestu k místnímu socketu.

Pokud připravujete první web, pokračujte [nastavením HTTPS](#první-web-s-https). Další příkazy a způsob zápisu najdete v [nápovědě ke konzoli](#práce-v-konzoli-dasg-ctl).

[Obsah](#digitalasg-042) · [Rejstřík voleb](#rejstřík-voleb)

## Jak brána zpracuje spojení

Klient se připojí na **virtuální IP adresu (VIP)** brány. Na zvoleném portu přijme spojení například služba HTTPS. Pokud požadavek vyhoví pravidlům, brána ho předá **cílovému serveru (backendu)**. Pro každý směr můžete nastavit jiné šifrování.

![Správa a cesta klientského požadavku přes bránu](assets/architektura.svg)

| Program | Úloha |
| --- | --- |
| `dasg-ctl` | Konzole správce. Posílá změny agentovi a zobrazuje stav uzlu. |
| `dasg-agent` | Řídí služby a jejich [procesy](#procesové-skupiny-a-limity-prostředků). Ověřuje změny, uchovává revize a klíče, spravuje certifikáty, aktualizace a členství v clusteru. |
| `dasg-xdp` | Připravuje [volitelný filtr v jádře](#zapnutí-síťového-filtru-xdp), čte čítače a řídí předávání TCP mezi dvěma branami. |
| `dasg-http` | Obsluhuje HTTP, HTTPS a HTTP/3, kontroluje požadavky i odpovědi a vybírá cíl pro web, API, WebSocket a gRPC. |
| `dasg-smtp` | Přijímá poštu na MX a obsluhuje odesílání přihlášených klientů. |
| `dasg-imap` | Zprostředkuje přihlášení a práci se schránkou přes IMAP. |
| `dasg-pop3` | Řídí přihlášení a stahování zpráv přes POP3. |
| `dasg-l4` | Předává proudy TCP a datagramy UDP. U TCP může ukončit TLS. |

Účet `dasg` vyhraďte bráně. Má přístup ke stavu a klíčům. Konzole se jako `root` připojuje přes `/run/dasg/agent.sock`. Pro antivirovou kontrolu zajistěte účtu `dasg` přístup ke ClamAV přes `/run/clamav/clamd.ctl`.

[Obsah](#digitalasg-042) · [Rejstřík voleb](#rejstřík-voleb)

## První web s HTTPS

Na bráně `asg01` zprovozníte web `https://web.example.test/`. Klient se připojí k bráně na portu 443. Brána otevře druhé šifrované spojení k serveru `192.0.2.20`.

### Co připravit předem

- Přiřaďte v Linuxu adresu `192.0.2.10` rozhraní `eth0`. Jméno `web.example.test` musí klientům ukazovat na tuto adresu.
- Na serveru `192.0.2.20:443` ověřte certifikát pro `origin.example.test`. Brána musí důvěřovat jeho vydavateli.
- Připravte [certifikát a klíč](#import-výměna-a-vydání-certifikátu) pro `web.example.test`. V příkladu nahraďte jména, adresy a cesty vlastními údaji.

### 1. Uložte certifikát do úložiště brány

V [konzoli](#práce-v-konzoli-dasg-ctl) na výzvě `dasg>` zadejte následující příkaz. Ověřte otisk `sha256` a platnost `not_after`. Název `web-v1` označuje uložený pár certifikátu a klíče.

```text
request certificate import web-v1 chain /root/web.pem key /root/web.key
```

### 2. Připravte návrh konfigurace

V téže konzoli nastavte certifikát `web` s odkazem na uložený pár, nastavte cílový server a vyberte pravidla. V režimu `monitor` brána zaznamenává shody s pravidly. `scan off` vypíná antivirovou kontrolu.

```text
configure
set certificates web names [web.example.test]
set certificates web source manual
set certificates web secret-ref web-v1
set backend web address 192.0.2.20
set backend web http port 443
set backend web http transport tls
set backend web tls-name origin.example.test
set backend web trust system
set profiles web rules asg-core-v1
set profiles web scan off
set profiles web filter-mode monitor
```

Pokračujte na výzvě `dasg#` [přiřazením portu a nasazením webu](#zprovoznění-webu-na-portu-443). Změny zatím zůstávají v návrhu.

[Obsah](#digitalasg-042) · [Rejstřík voleb](#rejstřík-voleb)

## Zprovoznění webu na portu 443

### 3. Propojte adresu, certifikát a cílový server

Pokračujte v [návrhu HTTPS](#první-web-s-https). Příkaz `edit` zkrátí další příkazy na nastavení jedné adresy. Příkazem `top` se vrátíte na nejvyšší úroveň konfigurace.

```text
edit virtual-ip 192.0.2.10
set address-management manual
set tls default-certificate web
set http backend web
set http hosts [web.example.test]
set http listen 443 transport tls
set http profile web
top
set local virtual-ip 192.0.2.10 interface eth0
```

Tři odkazy `web` vybírají různé objekty. `default-certificate` určuje certifikát pro klienty, `backend` cílový server a `profile` pravidla kontroly.

### 4. Zkontrolujte návrh

```text
show | compare
commit check
```

Porovnejte adresy, jména a porty s plánovaným zapojením. Očekávejte `valid: true` a `deployment: "prepared"`. Projděte také `warnings`. Web se tím ještě nespustí. Při chybě opravte návrh a kontrolu zopakujte. Příkaz `discard` zahodí návrh, importovaný pár zůstane v úložišti.

### 5. Nasaďte konfiguraci a vyzkoušejte web

Teprve po úspěšné kontrole zadejte v editoru `commit`. Poznamenejte si číslo `revision`. Po úspěšném uložení přejděte do provozního režimu a ověřte nasazení.

```text
exit
show status
show virtual-ip
show backend web
```

V `show status` musí `applied` odpovídat uložené revizi a služba HTTP na portu 443 má hlásit `ready: true`. Ze sítě klientů otevřete `https://web.example.test/`. Ověřte certifikát a obsah stránky. Při potížích pokračujte [diagnostikou HTTPS](#stav-služeb-a-diagnostika-https).

[Obsah](#digitalasg-042) · [Rejstřík voleb](#rejstřík-voleb)

## Práce v konzoli dasg-ctl

Příkazy se liší podle [režimu konzole](#první-spuštění-konzole). Pokud příklad začíná příkazem `configure`, začněte na výzvě `dasg>`. Pokud začíná příkazem `set`, přejděte nejprve do editoru (`dasg#`).

### Jak doplnit příkaz a zobrazit dostupné volby

V konzoli zadejte `help`. Na příkazové řádce Linuxu zobrazíte stejnou nápovědu pomocí `dasg-ctl --help` nebo `dasg-ctl -h`. V terminálu **Tab** doplní slovo nebo společnou část. **?** zobrazí možnosti bez odeslání řádku.

| Zadáte | Konzole nabídne |
| --- | --- |
| `show xd?` | Slova začínající na `xd`. |
| `show xdp ?` | `counters`, `metrics`, `drops` a podle sestavení také `live`. |
| `show xdp live by ?` | Možnosti [seskupení provozu](#měření-provozu-a-zahozených-paketů-v-xdp) včetně `listener`, `reason` a [`source`](#které-zdrojové-adresy-posílají-nejvíc-paketů). |
| `show limits 192.0.2.10 ?` | `http`, `smtp`, `imap`, `pop3` nebo `l4`. |
| `show protections profile ?` | Jméno profilu z uložené konfigurace. |
| `set ?` v editoru | Dostupné volby v právě otevřené části návrhu. |
| `run show ?` | Provozní výpisy i při editaci. |

Zkušební sestavení 0.42 se mohou lišit. Před použitím živého měření se ujistěte, že vám konzole nabídne `live`. Značka `<enter>` označuje úplný příkaz.

Doslovný otazník zadejte jako `\?`, v uvozovkách nebo po Ctrl+V. V dávce je součástí hodnoty. Řádek smí mít 16 KiB. První chyba zastaví dávku. Dříve uložené revize zůstanou v platnosti.

### Jak číst příklady

- `<údaj>` nahraďte vlastní hodnotou bez špičatých závorek.
- V popisu příkazu je `[parametr]` volitelný. U seznamu hodnot, například `[web.example.test]`, hranaté závorky napište.
- Kolem znaku `|` pište mezery. V příkazové řádce Linuxu ho uzavřete do uvozovek.
- Příkaz `top` vás v editoru vrátí na nejvyšší úroveň konfigurace. Tam začínají ukázky s `set`.

[Obsah](#digitalasg-042) · [Rejstřík voleb](#rejstřík-voleb)

## Prohlížení a úpravy návrhu konfigurace

### Jak zobrazit jednu část návrhu

Příkazem `edit` otevřete část konfigurace (větev). Pak stačí zadat zbytek cesty. Na výzvě `dasg>` si zobrazte porty [prvního webu](#první-web-s-https).

```text
configure
edit virtual-ip 192.0.2.10 http
show listen
```

Výsledek `{"443": {"transport": "tls"}}` znamená, že web používá port 443 s TLS. Uložené nastavení stejných portů zobrazíte v editoru příkazem `run show configuration virtual-ip 192.0.2.10 http listen`.

Příkaz `up` vás vrátí o jednu úroveň, `top` na začátek stromu.

### Jak upravit návrh

| Příkaz | Účinek |
| --- | --- |
| `set <cesta> <hodnota>` | Změní hodnotu. Text s mezerami uzavřete do uvozovek. `true` a `false` přepínají volbu. `[a,b]` nahradí celý seznam. |
| `delete <cesta>` | Odstraní pole nebo větev. |
| `disable`, `enable` | V `http`, `smtp`, `imap` nebo `pop3` vypne či zapne službu se zachováním nastavení. Lze doplnit cestu ke službě. |
| `undo` | Vrátí poslední úpravu, kterou konzole ještě neposlala agentovi. |
| `discard` | Zahodí celý návrh včetně změn, které už prošly kontrolou. |

`show | compare` ukáže změny v otevřené větvi. Před [kontrolou celého návrhu](#kontrola-a-nasazení-změn-konfigurace) zadejte `top`.

### Jak změnit formát výpisu

Za `show [<cesta>]` v editoru nebo `show configuration [<cesta>]` v provozním režimu přidejte jednu z možností.

- `| display max-depth 2` omezí JSON na dvě úrovně (lze zadat 1 až 16). `null` skryje zbytek.
- `| display set` vrátí úplné příkazy, `| display set relative` vynechá cestu k větvi. `show configuration commands` vypíše uloženou konfiguraci jako příkazy `set`.
- `| display toml` zachová úplné cesty. K exportu přidejte `| save <soubor>`. [Úplná záloha](#záloha-a-obnova-brány) se pořizuje samostatně.

[Obsah](#digitalasg-042) · [Rejstřík voleb](#rejstřík-voleb)

## Kontrola a nasazení změn konfigurace

V editoru `dasg-ctl` měníte **návrh konfigurace**. Příkaz `commit` z něj vytvoří očíslovanou **revizi**. Agent ji předá službám. Až ji služby převezmou, je nová konfigurace **nasazená**.

### 1. Zkontrolujte všechny změny v návrhu

Na výzvě `dasg#` postupně zadejte tyto příkazy.

```text
top
show | compare
commit check
```

- `top` zajistí, že uvidíte změny v celé konfiguraci. Ve výpisu `show | compare` označuje `-` původní hodnotu a `+` novou.
- `commit check` ověří návrh bez uložení nové revize. Na běžící bráně hledejte `valid: true` a `deployment: "prepared"`. Nové porty se tím ještě neotevřou.

Projděte i pole `warnings`. Při chybě návrh opravte a kontrolu zopakujte. Příkazem `discard` zahodíte celý návrh.

### 2. Uložte konfiguraci a spusťte nasazení

Po úspěšné kontrole zvolte **jeden** způsob uložení.

- Pro běžnou změnu zadejte `commit`.
- Chcete-li například na pět minut vyzkoušet přísnější filtr, použijte `commit confirmed 5`. Bez potvrzení se [obnoví předchozí konfigurace](#změna-konfigurace-s-automatickým-návratem).

Po uložení uvidíte `state: "succeeded"`. Poznamenejte si číslo revize v poli `revision`.

### 3. Ověřte, že služby převzaly novou revizi

V editoru zadejte `run show status`. Pokud jste už editor opustili příkazem `exit`, zadejte `show status`.

| Hodnota `deployment` | Co udělat |
| --- | --- |
| `applied` | Porovnejte `revision` a `applied` s číslem z kroku 2. U služby a portu ověřte `ready: true` a vyzkoušejte spojení od klienta. |
| `pending` | Nasazení ještě probíhá. Zopakujte výpis stavu. |
| `failed` | Zjistěte příčinu podle `code` a `service`. Zkontrolujte [stav služby](#stav-služeb-a-diagnostika-https) nebo [vraťte předchozí konfiguraci](#návrat-ke-starší-revizi-konfigurace). |
| `simulation` | Agent nastavení pouze simuluje. V tomto režimu žádné porty neotevře. |

[Obsah](#digitalasg-042) · [Rejstřík voleb](#rejstřík-voleb)

## Změna konfigurace s automatickým návratem

Pokud si chcete ověřit dopad přísnějšího filtrování na klienty, můžete změnu nasadit na omezenou dobu. Brána ji začne používat hned po nasazení. Když ji včas nepotvrdíte, agent obnoví předchozí konfiguraci v nové revizi.

### Jak na pět minut vyzkoušet blokování požadavků

Příklad navazuje na [web s profilem `web`](#první-web-s-https). Zjistěte, které další služby profil používají. Změna se projeví u všech, které nemají vlastní nastavení `filter-mode`. Na výzvě `dasg>` začněte přípravou návrhu.

```text
configure
set profiles web filter-mode enforce
show | compare
commit check
```

1. Po kontrole použijte **místo běžného `commit`** příkaz `commit confirmed 5`. Lhůtu lze nastavit na 1 až 60 celých minut.
2. V `run show status` zkontrolujte nasazenou revizi. `confirmation: "pending"` znamená, že běží lhůta do času `deadline`. Vyzkoušejte běžné požadavky ze sítě klientů.
3. **Chcete-li změnu ponechat**, zadejte do vypršení lhůty `confirm`. Můžete uvést číslo revize, například `confirm 13`. Očekávejte `confirmation: "confirmed"`.
4. **Pokud se služba chová chybně**, změnu nepotvrzujte. Po uplynutí lhůty ověřte v `run show status` novou revizi a vyzkoušejte službu znovu. V historii najdete u automatického návratu `rollback_of`.

Dokud brána čeká na potvrzení, další revizi neuložíte. Chyba `not_confirmable` znamená, že pro tuto změnu nelze použít automatický návrat. Například změny adres, portů a certifikátů vyžadují [běžné nasazení](#kontrola-a-nasazení-změn-konfigurace).

### Přerušené spojení nebo nedostupný server při ukládání

- **Spojení se přerušilo.** Po opětovném připojení zkontrolujte `show system commits` a `show status`. Znáte-li `operation_id`, použijte `show operation <id>` s 32 malými šestnáctkovými znaky. Před opakováním zjistěte, zda se revize už uložila.
- **Cílový server je nedostupný.** Při `backend_unavailable` zkontrolujte server a síť. Jen při plánované údržbě lze použít `commit force`. Výjimka platí pro nedostupnost cíle. Ostatní kontroly zůstávají v platnosti.

[Obsah](#digitalasg-042) · [Rejstřík voleb](#rejstřík-voleb)

## Návrat ke starší revizi konfigurace

Příkaz `rollback` načte starší nastavení do editoru. Rozepsané změny zahodíte příkazem `discard`.

### Jak vybrat a vrátit dřívější konfiguraci

Na výzvě `dasg>` vyhledejte požadovanou revizi, zde 12. V clusteru pracujte na vedoucím uzlu.

```text
show system commits
show configuration revision 12
show system commit diff revision 12
```

Vyberte revizi s `configuration_available: true`. Po 100 záznamech pokračujte příkazem `show system commits before <next_before>` s hodnotou z výpisu.

```text
configure
rollback revision 12
show | compare
commit check
```

`rollback` nahradí **celý návrh**. Zkontrolujte i odkazy na certifikáty. Výsledek uložte příkazem `commit` a [ověřte nasazení](#kontrola-a-nasazení-změn-konfigurace). Návratem z revize 15 k obsahu revize 12 vznikne revize 16 s `restored_from: 12`.

Návrat obnoví výběr ochran. Databáze ochran, blokace přihlášení a uložené klíče mají vlastní stav.

### Jak porovnat návrh s uloženými revizemi

V editoru `0` označuje výchozí revizi návrhu a `1` předchozí revizi. V provozním režimu ukáže poslední uloženou změnu `show system commit diff 1`.

| Příkaz v editoru | Co porovnáte nebo načtete |
| --- | --- |
| `compare` nebo `show \| compare` | Návrh proti jeho výchozí revizi v aktuální větvi. |
| `compare 1`, `compare 0 1` | Návrh proti předchozí revizi, případně dvě uložené revize bez vašich úprav. |
| `compare revision 12`, `compare file <soubor>` | Návrh proti konkrétní revizi nebo souboru. |
| `rollback 1`, `rollback 0` | Načtou do návrhu předchozí nebo výchozí revizi. |

Pro omezení historie nastavte `history-profiles <id>` s `keep-commits` (1–4 096), případně `max-age-days` (1–36 500) a `max-size-mib` (4–16 384). Profil vyberte přes `history-profile`. Před snížením limitů [zálohujte bránu](#záloha-a-obnova-brány).

[Obsah](#digitalasg-042) · [Rejstřík voleb](#rejstřík-voleb)

## Záloha a obnova brány

| Co potřebujete | Který příkaz použít |
| --- | --- |
| Připravit zálohu pro náhradní stroj | `save` v provozním režimu `dasg>`. |
| Přenést identitu a stav brány na prázdný stroj | `restore` před inicializací uzlu. |
| Použít uložené nastavení na běžící bráně | `load` v editoru `dasg#`. Identita cílového uzlu zůstane zachována. |
| Vrátit jen poslední změnu | [Návrat k dřívější revizi](#návrat-ke-starší-revizi-konfigurace) v editoru. |

### Jak vytvořit úplnou zálohu

Na výzvě `dasg>` zadejte `save /root/asg01-backup`. V clusteru použijte vedoucí uzel s dostatkem hlasů pro zápis. Zálohu zopakujte po změně konfigurace, certifikátů nebo sdíleného klíče.

> **Záloha je nešifrovaná.** Obsahuje i soukromé klíče TLS, klíč úložiště, účty ACME a v clusteru sdílený klíč PSK. Uchovejte ji s právy `0600` v chráněném úložišti mimo bránu.

Záloha zahrnuje uchované revize, katalog certifikátů, členství a místní stav uzlu. Externí databáze GeoIP a stav dalších strojů zajistěte zvlášť. Příkaz `show configuration | save /root/asg01-config` vyexportuje pouze konfiguraci.

### Obnova na prázdném stroji

Odstavte původní stroj. Na náhradním stroji připravte rozhraní, adresy a externí služby. Nainstalujte balíček a spusťte službu. V `dasg-ctl` ověřte `initialized: false`. Pak vyberte odpovídající postup.

- **Samostatná brána** – zadejte `restore /root/asg01-backup`. Obnoví se identita a poslední potvrzená revize. Zkontrolujte `show status`, `show virtual-ip` a certifikát při novém spojení.
- **Ztráta celého clusteru** – nejprve izolujte všechny původní členy. Jen na jednom náhradním uzlu zadejte `restore /root/asg01-backup confirm-isolation`. V `show cluster` ověřte novou generaci a vystavte [nové pozvánky](#založení-a-rozšíření-clusteru).

### Načtení konfigurace do editoru

`load <soubor>` i `load replace <soubor>` nahradí návrh a importují přiložené páry TLS. Příkaz `save` v editoru přidá do zálohy i rozepsaný návrh. Ten načtete pomocí `load`. **Zahozením návrhu přes `discard` už importované klíče neodstraníte.**

`load merge <soubor>` sloučí nastavení podle úplných cest. `load set [relative] <soubor>` přehraje příkazy `set`. Před [nasazením změn](#kontrola-a-nasazení-změn-konfigurace) ověřte jména uzlů a rozhraní.

[Obsah](#digitalasg-042) · [Rejstřík voleb](#rejstřík-voleb)

## Jak ověřit směrování a pravidla bez odeslání dat

Chcete-li zjistit, kam by brána poslala požadavek a která pravidla by použila, zadejte `explain`. Výsledek platí pro zadané podmínky. Dostupnost cílového serveru ověřte samostatným spojením.

### Kontrola uložené zálohy v Linuxu

V příkazové řádce Linuxu použijte [zálohu](#záloha-a-obnova-brány) nebo export konfigurace. Následující příkazy soubor pouze čtou.

```sh
dasg-ctl check /root/asg01-backup --node asg01
dasg-ctl plan /root/asg01-backup --node asg01
dasg-ctl explain /root/asg01-backup 192.0.2.10 web.example.test GET / --port 443
```

`check` ověří konfiguraci. S `--node` vypíše jméno a porty vybraného uzlu. `plan` ukáže rozhraní a porty v `bindings`, cíle v `backends`, ochranu vstupu v `ingress` a pravidla přihlášení v `login_groups` a `login_policies`. Bez výběru uzlu zahrne všechna přiřazení.

| Příkaz za `dasg-ctl` | Výstup |
| --- | --- |
| `export <záloha>` | Normalizovaná konfigurace bez soukromých klíčů. |
| `openapi <soubor.json> <id>` | Náhled převodu na [kontrakt API](#ochrana-api-podle-specifikace-openapi). |
| `geoip inspect <databáze.mmdb>` | Vlastnosti databáze. |
| `geoip test <záloha> <profil> <ip> --assets-dir <adresář> [--mx]` | Vyhodnocení zdroje, volitelně pro MX. |

### Jak v konzoli ověřit výběr cíle a pravidel

V konzoli `dasg-ctl` vynechte cestu k souboru. Na výzvě `dasg>` použije `explain` uloženou konfiguraci, v editoru váš návrh. První příklad testuje přístup na `/admin` z adresy `198.51.100.27`. Další vyžadují odpovídající služby a skupiny.

```text
explain 192.0.2.10 web.example.test GET /admin --port 443 --source 198.51.100.27
explain 192.0.2.10 smtp 587 --source 198.51.100.27
explain network-groups office 192.0.2.3
explain country-groups home SK
explain port-groups management tcp 8443
explain request-objects admin web.example.test GET /admin
```

Místo `smtp` lze použít `imap`, `pop3`, `tcp` či `udp`. Podle potřeby přidejte `--at <čas-UTC>` a `--assets-dir <adresář>`.

[Obsah](#digitalasg-042) · [Rejstřík voleb](#rejstřík-voleb)

## Stav služeb a diagnostika HTTPS

Pokud web po změně neodpovídá, ověřte postupně revizi, port a cílový server. Příkazy zadejte v provozním režimu `dasg>` na bráně, která má přijímat spojení.

### Jak ověřit dostupnost HTTPS

```text
show status
show virtual-ip
show backend web
show configuration profiles web
```

V editoru přidejte před každý příkaz `run`, například `run show virtual-ip`. Samotné `show virtual-ip` v kořeni editoru zobrazí návrh. Ukázky výstupů v příručce jsou zkrácené a používají smyšlené údaje.

```json
{
  "node": "asg01", "revision": 12, "applied": 12,
  "deployment": "applied",
  "services": [{
    "service": "http", "revision": 12, "ready": true,
    "listeners": [{"ip": "192.0.2.10", "port": 443, "ready": true}]
  }]
}
```

1. **Revize** – v ukázce služba HTTP převzala revizi 12. Čísla `revision` a `applied` se shodují. Při `pending` přepnutí ještě probíhá. Při `failed` zkontrolujte `code` a případně `service`. Po odstranění příčiny agent nasazení zopakuje. V režimu `simulation` služba porty neotevírá.
2. **Adresa a port** – v `show virtual-ip` ověřte `node` a `addresses`. Seznam `listeners` vychází z konfigurace. Otevřený port ověřte v `show status` pod `services[].listeners` u správného procesu a skupiny. Při `listeners_truncated: true` je přehled zkrácený.
3. **Cílový server** – porovnejte `applied_revision` a `revision` v `show backend web`. U [skupiny serverů](#cílový-server-a-šifrování-spojení-k-němu) zkontrolujte dostupnost konkrétního člena pro HTTP.
4. **Pravidla** – v `show configuration profiles web` ověřte profil ochrany. Pokud odebíráte aktualizace, ověřte také [revizi databáze na portu](#jak-ověřit-které-ochrany-služba-používá). Ze sítě klientů zkontrolujte certifikát a odpověď webu.

[Obsah](#digitalasg-042) · [Rejstřík voleb](#rejstřík-voleb)

## Import, výměna a vydání certifikátu

V příkladu HTTPS je `web` název certifikátu v konfiguraci a `web-v1` odkaz na konkrétní certifikát a soukromý klíč v úložišti. Při výměně použijte pro nový pár jiné jméno, například `web-v2`.

### Výměna ručně spravovaného certifikátu

1. Připravte soubor PEM s certifikátem webu a za ním mezilehlými certifikáty. Druhý soubor PEM musí obsahovat jeden nešifrovaný klíč PKCS#8 a mít práva `0400` nebo `0600`.
2. V provozním režimu `dasg>` importujte nový pár a zkontrolujte otisk `sha256` a platnost `not_after`.

```text
request certificate import web-v2 chain /root/new.pem key /root/new.key
show certificates
```

3. Pro výměnu u již nastaveného certifikátu `web` zadejte `request certificate activate web secret-ref web-v2`. Při souběžné změně katalogu zkontrolujte `show status` a ověřte, který pár má brána použít.
4. Zkontrolujte certifikát při novém spojení a pořiďte [novou zálohu](#záloha-a-obnova-brány).

### Vydání certifikátu přes ACME

Nejprve [nastavte ACME](#nastavení-certifikátu-a-ověření-domény-přes-acme) bez přiřazení nové identity ke službě a přečtěte si podmínky autority. Pokud s nimi souhlasíte, požádejte o vydání a zkontrolujte stav objednávky.

```text
request certificate issue <certifikát> secret-ref <reference> accept-terms
show certificate orders
```

Počkejte na `issued`. Příkazem `show certificates` ověřte jména a platnost. Zadejte `request certificate activate <certifikát> secret-ref <reference>` a poté certifikát přiřaďte ke službě.

Při `acme_uncertain_order` ověřte stav objednávky u autority. Teprve po vyřešení nesrovnalosti uzavřete na vedoucím uzlu místní záznam. Číslo generace zjistíte v `show certificate orders`. Příkaz zadejte na jednom řádku.

```text
request certificate abandon <id> secret-ref <ref> generation <n> confirm-reconciled
```

[Obsah](#digitalasg-042) · [Rejstřík voleb](#rejstřík-voleb)

## Nastavení certifikátu a ověření domény přes ACME

V editoru pod `certificates <id>` uveďte jména pokrytá certifikátem v `names`. Volba `secret-ref` odkazuje na pár v úložišti. Na [virtuální adrese](#profily-tls-a-výběr-certifikátu) vybíráte certifikát podle `<id>`.

| Jak certifikát získáte | Nastavení |
| --- | --- |
| Vlastní certifikát | Nejprve [importujte pár](#import-výměna-a-vydání-certifikátu). Nastavte `source manual` a `secret-ref` na jméno použité při importu. |
| Certifikát od autority přes ACME | Zvolte `source acme`, zadejte nejvýše 16 jmen a vyplňte nastavení `acme` podle způsobu ověření domény. |

### Jak autorita ověří doménu

Při `http-01` musí autorita dosáhnout na bránu přes HTTP. Při `dns-01` ověřuje záznam v DNS. Pro jméno s hvězdičkou použijte `dns-01`. Následující volby patří pod `certificates <id> acme`.

| Pole | Význam |
| --- | --- |
| `challenge` | `http-01` pro ověření přes HTTP, `dns-01` přes DNS. Zástupná DNS jména vyžadují `dns-01`. |
| `directory` | Absolutní HTTPS adresa rozhraní autority. |
| `contact` | Kontaktní adresa ve formátu `mailto`. |
| `addresses` | Pro `http-01` seznam 1 až 16 obsluhovaných adres. |
| `dns-secret-ref` | Odkaz na oprávnění poskytovatele pro `dns-01`. |
| `renew` | Přepínač automatického obnovování. |

Pro `dns-01` musí mít brána přístup k rozhraní poskytovatele DNS. Po [nasazení konfigurace](#kontrola-a-nasazení-změn-konfigurace) zkontrolujte [objednávky a platnost certifikátů](#import-výměna-a-vydání-certifikátu).

[Obsah](#digitalasg-042) · [Rejstřík voleb](#rejstřík-voleb)

## Jak ověřit, které ochrany služba používá

Základní pravidla služby zobrazíte příkazem `show configuration profiles web`. Nahraďte `web` názvem svého profilu. Pokud brána [odebírá databázi ochran](#odběr-aktualizací-a-odesílání-událostí), zkontrolujte v režimu `dasg>` také konkrétní filtry a stav portů.

```text
show protections
show protections profile web
show cve
```

Za `show protections` můžete uvést aplikaci, CVE, bulletin nebo ID filtru. Při `protections_unavailable` ověřte odběr `protections` a stav aktualizací v `show status`. Příklad ukazuje port, který zatím není připraven.

```json
{
  "node": "asg01", "profile": "web", "catalog_revision": 1,
  "services_at_revision": false,
  "configured_listeners": [{
    "ip": "192.0.2.10", "port": 443, "process_group": "default",
    "filter_mode": "monitor", "ready": false,
    "required_protection_revision": 1
  }]
}
```

Brána už zná revizi 1. V `show status` ověřte u uvedeného procesu `ready`, port a `protection_revision`. Po převzetí všech místních portů a nasazení revize očekávejte `services_at_revision: true`. U profilu bez místních portů zůstane hodnota `false`. V režimu `monitor` sledujte rozhodnutí bez vynucení.

### Jak přidat ochranu do profilu

```text
stage protections <profil> <id-ochrany> ...
stage cve <profil-cve> <id-ochrany>
```

První příkaz přidá 1 až 64 ID do existujícího profilu ochrany. Druhý připraví [profil CVE](#záznamy-brány-a-serveru-ke-zranitelnosti-cve) z položky s CVE. Změnu výběru [zkontrolujte a nasaďte](#kontrola-a-nasazení-změn-konfigurace).

Kompatibilní podepsané aktualizace vybraných ochran používá brána automaticky, bez příkazu `commit`. Při `refresh_failed` ověřte `catalog_valid` a platnou revizi. V `deferred` porovnejte `min_engine` s `engine_version`. `active_version: null` značí chybějící slučitelnou variantu.

`request cve import <soubor>` načte [serverovou událost](#jak-importovat-událost-cve-z-cílového-serveru) do 4 096 bajtů.

[Obsah](#digitalasg-042) · [Rejstřík voleb](#rejstřík-voleb)

## Odběr aktualizací a odesílání událostí

Pokud chcete odebírat aktualizace nebo předávat události, zaregistrujte každou bránu zvlášť. Na výzvě `dasg>` zadejte s údaji od vydavatele celý příkaz na jednom řádku.

```text
request central register <url> group <skupina> installation <instalace>
    [token-file <soubor>] [ca <soubor>] [events]
    [updates <kanál> root <soubor> streams <odběr> ...]
```

| Volba | Význam |
| --- | --- |
| `<url>`, `group`, `installation` | Adresa HTTPS, skupina a identita instalace podle oprávnění. Jméno uzlu převezme agent. |
| `token-file` | Při první registraci jednorázový údaj v souboru s právy `0400` nebo `0600`. Po úspěchu jej bezpečně odstraňte. |
| `ca` | Vlastní kořen důvěry pro toto spojení. Při vynechání se použije systémová důvěra. |
| `events` | Výslovný souhlas s předáváním událostí. Lze odebírat aktualizace bez odesílání událostí. |
| `updates`, `root` | Kanál a nezávisle získaný počáteční kořen důvěry pro ověření podepsaných dat. |
| `streams` | Jeden až tři různé odběry oddělené mezerami. `protections` pro ochrany, `reputation` pro reputaci a `ioc` pro indikátory. |

Vyberte `events`, `updates` nebo obojí. Potvrzení `accepted` znamená přijetí žádosti. Ověřte připravenost přes `show status` a platnost dat přes `show protections`.

Při změně odběru zopakujte registraci se stejnou identitou bez `token-file`. Před ukončením odběru odstraňte z profilů odkazy na odebíraná data a nasaďte změny. Pak zadejte `request central disable`. Změna registrace se projeví ihned, bez restartu a bez příkazu `commit`.

### Které údaje odesílá brána při kontrole aktualizací

Při každé kontrole aktualizací předává uzel vydavateli verzi brány, verzi modulu pro vyhodnocování pravidel a revizi instalovaného katalogu ochran. Bez katalogu hlásí revizi `0`. Novou revizi potvrdí při příští kontrole. V clusteru hlásí každý člen vlastní stav.

Tyto tři údaje se předávají i bez volby `events`. Součástí hlášení nejsou seznamy filtrů ani konfigurace služeb.

[Obsah](#digitalasg-042) · [Rejstřík voleb](#rejstřík-voleb)

## Založení a rozšíření clusteru

Příklad propojí dvě brány (`asg01` a `asg02`) a třetí uzel (`asg03`), který se účastní hlasování. Všichni členové uchovávají stav. Po přidělení hlasu rozhodují o zápisech. Klienty obsluhují pouze uzly s rolí `gateway`.

Pro komunikaci členů vyhraďte chráněnou síť. Použijte buď IPv4, nebo IPv6. Výchozí port je TCP 7443. Příkazy zadávejte v provozním režimu `dasg>`.

### 1. Na asg01 založte cluster a vystavte pozvánku

Na [inicializované bráně](#první-spuštění-konzole) zkontrolujte `show status`. Pokud revize čeká na [potvrzení](#změna-konfigurace-s-automatickým-návratem), rozhodněte nejprve, zda ji ponecháte.

```text
request cluster initialize office address 192.0.2.31
request cluster node asg02 approve address 192.0.2.32 role gateway
request cluster node asg02 export-join file /root/asg02.join
```

Volitelný `port <číslo>` patří za adresu. Pro schválení člena a další změny členství použijte vedoucí uzel uvedený v `leader`.

> **Pozvánka obsahuje klíč celého clusteru.** Držitel klíče se může vydávat za jiného člena. Přeneste ji chráněnou cestou do soukromého adresáře správce a odstraňte zdrojovou kopii. Soubor musí patřit správci, mít práva `0400` nebo `0600` a žádné další odkazy.

### 2. Na prázdném asg02 přijměte pozvánku

```text
request cluster join file /root/asg02.join
```

Po potvrzení přijetí konzole odstraní importovanou kopii. Při ručním `request cluster join 192.0.2.31` zadejte údaje včetně klíče až na výzvu.

### 3. Na vedoucím uzlu přidělte asg02 hlas

V `show cluster` počkejte, až připojený člen `asg02` dokončí synchronizaci.

```text
request cluster node asg02 activate
show cluster
```

Ověřte přechod `asg02` ze stavu `learner` na `active`. Pro zápis teď potřebujete oba hlasy. Kroky pro přidání člena zopakujte s uzlem `asg03`, adresou `192.0.2.33` a rolí `voter`. Pro zápis pak stačí většina dvou hlasů ze tří (kvórum). Na obou branách ověřte [přiřazení VIP](#přiřazení-adresy-k-rozhraní-na-každé-bráně).

[Obsah](#digitalasg-042) · [Rejstřík voleb](#rejstřík-voleb)

## Stav clusteru a sdílení dat mezi branami

Na každém uzlu zadejte `show cluster` nebo `show cluster detail`. Výpis ukazuje stav z pohledu daného uzlu. Porovnejte identifikátor clusteru `generation`, vedoucí uzel `leader`, revizi konfigurace `revision`, verzi katalogu certifikátů `catalog` a stav členů. `voters` udává počet hlasů, `quorum` počet potřebný k zápisu. Skutečnou dostupnost většiny ověří cluster při zápisu.

### Sdílení počtu chyb při přihlášení a předávání TCP

V části `capabilities` výpisu `show cluster` hledejte údaje o druhé bráně. Ukázka z `asg01` zachycuje funkční spojení s `asg02`.

```json
{
  "supported": ["login-window", "tcp-handoff"],
  "peers": [{
    "id": "asg02", "connected": true,
    "negotiated": ["login-window", "tcp-handoff"],
    "login_synced": true
  }],
  "handoff_peer": "asg02", "handoff_ready": true
}
```

- **`supported`** uvádí místní možnosti. **`negotiated`** platí pro konkrétní dvojici připojených bran. Hlasující uzel bez klientského provozu tato data nevyměňuje.
- **`login-window`** umožní sloučit [potvrzená selhání](#společná-blokace-přihlášení-napříč-službami) při stejné revizi a členství. `login_synced: true` znamená, že druhá brána potvrdila dosavadní místní změny a příjem nečeká na další data. Při `false` ověřte spojení, revize a hodiny na obou stranách.
- **`tcp-handoff`** znamená podporu předávání. Připravenost potvrzuje `handoff_ready` na obou branách. Bez nastaveného spoje je `false` a chybí `handoff_peer` i `handoff_reason`.

### Jak aktualizovat členy clusteru po jednom

Po připojení používají brány jen funkce, které obě podporují. Základní řízení clusteru funguje i bez nich. Bez `login-window` počítá brána samostatně. Nové předávání TCP zapněte až po aktualizaci všech členů včetně hlasujících. Chyba `tcp_handoff_capability_required` značí, že některý člen podporu nepotvrdil.

Aktualizujte [po jednom uzlu](#údržba-uzlů-a-obnova-clusteru-při-ztrátě-kvóra). Před dalším ověřte nasazení, členství, hlasy a obnovenou výměnu s ostatními.

[Obsah](#digitalasg-042) · [Rejstřík voleb](#rejstřík-voleb)

## Údržba uzlů a obnova clusteru při ztrátě kvóra

### Plánované odstavení asg02

Ověřte kapacitu zbývající brány a většinu hlasů i po zastavení služby. V clusteru se dvěma hlasy výpadek jednoho uzlu znemožní zápis. Při nastaveném [předávání TCP](#předávání-tcp-mezi-branami) zkontrolujte `handoff_ready` na obou stranách. Přesměrujte nové klienty v okolní síti. Na vedoucím uzlu zahajte odstavení.

```text
request cluster node asg02 drain
show cluster
```

Ve stavu `draining` brána dokončuje otevřená spojení a dál hlasuje. **Službu zastavte až ve stavu `maintenance`.** Při předávání TCP nelze běžně odstavit oba protějšky současně. Příkaz `request cluster node asg02 drain force` přeruší i otevřená spojení.

Po údržbě spusťte službu, ověřte spojení s clusterem a na vedoucím uzlu zadejte `request cluster node asg02 resume`. Před návratem provozu ověřte na `asg02` výpisy `show status`, `show virtual-ip`, `show cluster` a dostupnost cíle.

### Trvalé odebrání uzlu asg02 z clusteru

1. Převeďte bránu do stavu `maintenance`. Pokud je právě vedoucím uzlem, vyčkejte, až cluster zvolí jiného člena.
2. Na vedoucím uzlu zadejte `request cluster node asg02 remove`. V náhledu ověřte číselné ID `raft_id`, zbývající hlasy a nové kvórum. Pokud zůstanou dva hlasy, pro zápis potřebujete oba.
3. Odebrání potvrďte příkazem `request cluster node asg02 remove confirm <raft_id>`. Vyřazený stroj izolujte, stále zná sdílený klíč.

### Jak obnovit cluster z jediného dostupného člena

`request cluster recover` jen prověří zdroj. Porovnejte `eligible`, `recoverable`, `recoverable_catalog` a `missing_objects` na přeživších členech.

> Při ztrátě kvóra nejprve izolujte všechny ostatní členy od klientů a clusteru. Zvolený uzel může postrádat novější změny.

Pouze na uzlu vybraném pro obnovu zadejte `request cluster recover <cluster> confirm-isolation`. Ověřte novou generaci a znovu připojte ostatní uzly. Při ztrátě všech členů použijte [zálohu](#záloha-a-obnova-brány).

[Obsah](#digitalasg-042) · [Rejstřík voleb](#rejstřík-voleb)

## Rejstřík voleb

V editoru má příkaz obvykle tvar `set <větev> <id> <pole> <hodnota>`. Například `set profiles web scan off` mění volbu `scan` v profilu `web`. ID začíná malým písmenem ASCII a obsahuje nejvýše 63 malých písmen, číslic a spojovníků.

Sdílený profil nastavte jednou. Ve službách pak použijte jeho jméno. Úpravou profilu změníte všechny služby, které na něj odkazují. Pro změnu jediné služby jí přiřaďte jiný profil. Před [nasazením](#kontrola-a-nasazení-změn-konfigurace) zkontrolujte celý návrh.

| Oblast | Větve a související volby |
| --- | --- |
| Nasazení | [nodes, local, virtual-ip](#virtuální-ip-adresa-a-služby-na-ní) · [backend, health-checks](#cílový-server-a-šifrování-spojení-k-němu) · [process-groups](#procesové-skupiny-a-limity-prostředků) · [history-profiles](#návrat-ke-starší-revizi-konfigurace) |
| Šifrování | [tls-profiles, tls](#profily-tls-a-výběr-certifikátu) · [certificates, acme](#nastavení-certifikátu-a-ověření-domény-přes-acme) |
| Ochrana | [profiles](#výběr-pravidel-v-profilu-ochrany) · [limits, score, exceptions](#limity-přihlášení-skóre-a-výjimky-z-pravidel) · [reputation](#jak-reagovat-na-rizikovou-ip-adresu) · [CVE](#záznamy-brány-a-serveru-ke-zranitelnosti-cve) |
| Přístup | [network-groups, port-groups](#skupiny-sítí-a-portů) · [country-groups, geoip-profiles, geoip-sources](#přístup-podle-země-původu-ip-adresy) · [schedules, access-policies, concurrency-limits](#časová-omezení-přístupu-a-limity-spojení) · [login-groups, login-policies](#společná-blokace-přihlášení-napříč-službami) |
| Web | [http, http-instances, listen](#jména-webů-a-vstupní-porty-http) · [header-profiles](#úprava-hlaviček-požadavků-a-odpovědí-http) · [http-policies, request-objects, http-routes](#výběr-požadavků-a-cílového-serveru-http) · [api-contracts](#ochrana-api-podle-specifikace-openapi) |
| Kontroly HTTP | [security-policies, request-limits](#přístup-k-webu-a-limity-požadavků-http) · [inspection-profiles](#kontrola-obsahu-rest-soap-a-graphql) · [GraphQL](#dotazy-graphql) · [operations](#povolené-operace-http-a-formát-zpráv) · [gRPC](#volání-grpc-a-signalizace-webrtc) · [fields, authentication](#pole-http-a-výsledek-přihlášení-přes-web) · [webrtc-profiles](#jak-povolit-zvuk-obraz-a-data-při-signalizaci-webrtc) |
| Pošta | [smtp, imap, pop3](#smtp-imap-a-pop3) · [přihlášení a DANE](#přihlášení-k-poštovnímu-serveru) · [limity SMTP, antispam-profiles](#kontroly-zpráv-a-limity-provozu-smtp) · [dmarc-report-profiles](#odesílání-hlášení-dmarc) · [smtp-relay-profiles](#odchozí-server-smtp-pro-hlášení-dmarc) |
| Síť | [tcp-services, udp-services](#předávání-spojení-tcp-a-datagramů-udp) · [routing, bgp](#směrovací-volby-bgp) · [network-protection, ingress-limits, xdp](#zapnutí-síťového-filtru-xdp) |

[Obsah](#digitalasg-042)

## Virtuální IP adresa a služby na ní

Virtuální IP adresa (VIP) je adresa brány, na kterou se připojují klienti. Pod `virtual-ip <vip>` zvolte služby na této adrese. Pokud ji obsluhuje více bran, mají stejné nastavení služeb. Každé bráně zvlášť přiřaďte síťové rozhraní.

| Pole | Účinek |
| --- | --- |
| `address-management` | Pro balíček použijte `manual`. Adresu připravte v operačním systému. Správa přes `dasg` s `prefix-length` vyžaduje oprávnění ke změně adres, které agent v balíčku nemá. |
| `backend` | Volitelný společný cíl. Služba může mít vlastní. |
| `tls` | [Výchozí certifikát a vazby SNI](#profily-tls-a-výběr-certifikátu). |
| `http`, `http-instances <id>` | [Web a API](#jména-webů-a-vstupní-porty-http) na samostatných portech. |
| `smtp`, `imap`, `pop3` | [Poštovní služby](#smtp-imap-a-pop3) včetně vstupních portů. |
| `tcp-services <id>`, `udp-services <id>` | Vazba [transportní služby](#předávání-spojení-tcp-a-datagramů-udp) na cíl. |
| `network-protection`, `dedicated-ingress` | [Ochrana XDP](#zapnutí-síťového-filtru-xdp) a vyhrazení adresy pro vstup. |
| `advertise` | `off` nebo [`bgp`](#směrovací-volby-bgp). U balíčku ponechte `off`. |

### Přiřazení adresy k rozhraní na každé bráně

V editoru přiřaďte adresu rozhraní na každé bráně, která má přijímat provoz. Následující příklad předpokládá rozhraní `eth0` na obou uzlech.

```text
set nodes asg01 virtual-ip 192.0.2.10 interface eth0
set nodes asg02 virtual-ip 192.0.2.10 interface eth0
```

Na `asg01` můžete první příkaz zkrátit na `set local virtual-ip 192.0.2.10 interface eth0`. Uloží se pod `nodes asg01`. Při zakládání VIP pro dvojici bran přidejte obě vazby v témže návrhu.

### Kdy je nutná odstávka

Chyba `cluster_fencing_required` znamená, že změna vyžaduje [údržbu](#údržba-uzlů-a-obnova-clusteru-při-ztrátě-kvóra) všech dosavadních bran dané VIP. Platí i pro přidání další brány ke stávající VIP, změnu cíle, rozhraní či odebrání portu. Naplánujte odstávku a před změnou vyčkejte na `maintenance`. Požadavek platí i při `commit force`.

[Obsah](#digitalasg-042) · [Rejstřík voleb](#rejstřík-voleb)

## Cílový server a šifrování spojení k němu

Brána vybere cíl podle odpovídajícího pravidla služby, pak podle její volby `backend` a nakonec podle výchozího cíle VIP. Další možnost se uplatní jen při vynechané volbě. Chybný odkaz zastaví `commit check`. Výpadek serveru nepřesměruje požadavek do jiné aplikace.

U `backend <id>` určete `address` nebo `members <člen> address` pro 1 až 64 různých IP. Pro každý používaný protokol nastavte `port` a `transport`. Číslo portu samo TLS nezapíná.

| Protokol backendu | Přípustný `transport` |
| --- | --- |
| `http` | `tls`, `plain` |
| `smtp` pro MX, `submission`, `imap` | `tls`, `starttls`, `plain` |
| `pop3` | `tls`, `stls`, `plain` |

Při `tls` se spojení šifruje od začátku. `starttls` a `stls` vyžadují přechod na TLS. Nastavte `tls-name`, `trust system` nebo jméno svazku důvěry a případně `tls-profile`. Při `plain` putují data včetně hesel k cíli nešifrovaně.

### Rozdělení požadavků mezi dva webové servery

U [webu z příkladu HTTPS](#první-web-s-https) nahraďte jednu adresu dvěma servery v jednom návrhu. Oba musí mít platný certifikát pro `origin.example.test` a na cestě `/ready` vracet stav 200.

```text
delete backend web address
set backend web members web01 address 192.0.2.20
set backend web members web02 address 192.0.2.21
set backend web balance http least-requests
set health-checks ready http path /ready
set health-checks ready http expected-status 200
set backend web health-check http ready
```

`least-requests` pošle požadavek na server s nejmenším počtem rozpracovaných požadavků. Po [nasazení](#kontrola-a-nasazení-změn-konfigurace) zkontrolujte oba servery v `show backend web`.

Volbou `balance` pro daný protokol můžete vybírat i podle počtu spojení (`least-connections`), zdroje (`source-hash`) nebo střídáním serverů (`round-robin` s volitelnou vahou `weight`). Při `failover` zvolí brána dostupný server s nejnižší hodnotou `priority`. Každý člen musí mít jinou prioritu.

[Obsah](#digitalasg-042) · [Rejstřík voleb](#rejstřík-voleb)

## Dostupnost cílových serverů

### Proč web02 nepřijímá provoz?

Po nasazení [dvou serverů](#cílový-server-a-šifrování-spojení-k-němu) vyhledejte v `show backend web` položku `members` pro `http`. U jednoho člena může výpis vypadat takto.

```json
{
  "member": "web02", "protocol": "http", "active": 0,
  "available": false, "reason": "health_check"
}
```

`active: 0` znamená, že server právě nic nezpracovává. Důležité je `available: false`. Důvod `health_check` říká, že selhala pravidelná kontrola dostupnosti.

1. Zkontrolujte `last_check` a ověřte spojení z brány na příslušnou adresu a port.
2. Ověřte jméno a platnost certifikátu serveru. Na cestě `/ready` očekávejte stav 200.
3. Po opravě vyčkejte na `available: true`. Zopakujte klientský požadavek a zkontrolujte výpis na každé bráně.

### Jak často brána kontroluje server

V `health-checks ready` udává `interval-s` rozestup kontrol v sekundách a `timeout-ms` dobu čekání na odpověď v milisekundách. `fall` určuje počet chyb pro vyřazení a `rise` počet úspěchů pro návrat do provozu.

Pokud u cílového serveru nastavíte `probe-on-commit true`, brána při kontrole i uložení konfigurace zkusí navázat spojení TCP. Funkčnost aplikace a její certifikát ověřte zvlášť.

### Jak vyřadit web02 kvůli údržbě

V editoru zadejte `set backend web members web02 drain true`. Po [nasazení změny](#kontrola-a-nasazení-změn-konfigurace) počkejte v `show backend web` na `active: 0`. Po údržbě změňte `drain` na `false`, uložte konfiguraci a ověřte dostupnost. Stav členů se sleduje zvlášť pro každou bránu, službu a port.

[Obsah](#digitalasg-042) · [Rejstřík voleb](#rejstřík-voleb)

## Procesové skupiny a limity prostředků

Procesovou skupinou oddělíte služby stejného protokolu, kterým chcete přidělit vlastní prostředky. Jméno skupiny uveďte u služby v poli `process-group`. Bez odkazu se použije `default`. Například `set process-groups internal workers 2` určí počet pracovních vláken přiřazeného procesu.

| Pole | Význam |
| --- | --- |
| `workers` | Počet pracovních vláken od 1 do 64. Při vynechání se použijí dvě. |
| `cpu-weight` | Relativní váha CPU v rozsahu 1 až 10 000. |
| `memory-mib` | Paměťový rozpočet v rozsahu 64 až 1 048 576 MiB. |
| `capacity` | Společný objekt limitů klientských spojení a navazování spojení. |
| `max-connections` | Celkový počet souběžných spojení od 1 do 65 535. |
| `connections-per-source` | Kolik spojení z celkového limitu smí využít jedna zdrojová IP adresa. |
| `max-handshakes` | Souběžná navazování spojení. Nejvýše 512 a současně do limitu všech spojení. |
| `handshakes-per-source` | Souběžná navazování od jednoho zdroje v rámci obou omezení. |

Když nastavíte `capacity`, zadejte všechna čtyři poslední pole tabulky. Každá hodnota musí být alespoň 1. U `default` lze měnit jen kapacitu. Na uzlu může běžet až 32 protokolových procesů. Přesun služby mezi skupinami může ukončit spojení.

### Jak omezit počet spojení jedné webové služby

V editoru vytvořte skupinu `internal` a přiřaďte ji k webu. Celkem může mít otevřeno 2 000 spojení. Jedna zdrojová adresa jich smí využít nejvýše 40.

```text
set process-groups internal workers 2
set process-groups internal capacity max-connections 2000
set process-groups internal capacity connections-per-source 40
set process-groups internal capacity max-handshakes 32
set process-groups internal capacity handshakes-per-source 4
set virtual-ip 192.0.2.10 http process-group internal
```

Po [nasazení](#kontrola-a-nasazení-změn-konfigurace) zkontrolujte v `show status`, že je proces HTTP ve skupině `internal` připravený a obsluhuje požadovaný port.

[Obsah](#digitalasg-042) · [Rejstřík voleb](#rejstřík-voleb)

## Profily TLS a výběr certifikátu

Profil TLS určuje, na jakém šifrování se mohou obě strany dohodnout. Certifikát určuje, pro které jméno se brána klientovi prokáže. V editoru použijte tato nastavení.

```text
set tls-profiles <id> <pole> <seznam>
set virtual-ip <vip> tls default-certificate <certifikát>
set virtual-ip <vip> tls sni <dns-jméno> <certifikát>
```

Klientská služba a odchozí spojení používají samostatné odkazy `tls-profile`. Bez odkazu se používá TLS 1.3. Stejný profil lze sdílet. Jeho úprava platí pro všechny odkazy. Do profilu patří tři seznamy bez duplicit.

| Pole | Podporované položky |
| --- | --- |
| `versions` | `1.3` |
| `cipher-suites` | `TLS_AES_128_GCM_SHA256`, `TLS_AES_256_GCM_SHA384`, `TLS_CHACHA20_POLY1305_SHA256` |
| `key-exchange-groups` | `X25519MLKEM768`, `X25519`, `secp256r1`, `secp384r1` |

U HTTP/3 musí příchozí profil obsahovat `TLS_AES_128_GCM_SHA256`. Před změnou ověřte, že se na některé z povolených možností dokážou dohodnout klienti s bránou i brána s cílovým serverem.

### Který certifikát dostane klient

`default-certificate` vybírá [objekt certifikátu](#nastavení-certifikátu-a-ověření-domény-přes-acme) pro danou adresu. Pomocí `sni` vyberete jiný certifikát podle jména, které klient pošle při navázání TLS. Každý použitý certifikát musí pokrývat odpovídající jméno. U služby HTTP je limit 256 záznamů SNI na adrese.

Jméno v TLS, povolené jméno v HTTP a jméno pro ověření backendu se kontrolují v různých fázích. Povolení jména v certifikátu samo o sobě nepovolí jeho použití v HTTP. Zkontrolujte současně [hosts](#jména-webů-a-vstupní-porty-http) a [tls-name](#cílový-server-a-šifrování-spojení-k-němu).

[Obsah](#digitalasg-042) · [Rejstřík voleb](#rejstřík-voleb)

## Výběr pravidel v profilu ochrany

Profil sdružuje pravidla a kontroly, které má brána použít pro danou službu. Například `set virtual-ip 192.0.2.10 http profile web` přiřadí webu profil `web`. Pro obecné služby TCP a UDP se odkaz jmenuje `policy`.

V editoru měňte profil příkazem `set profiles <id> <pole> <hodnota>`. Pokud ho sdílí více služeb, musí každá podporovat zvolené kontroly.

| Pole | Hodnota a účinek |
| --- | --- |
| `filter-mode` | `monitor` eviduje rozhodnutí pravidel, `enforce` uplatní jejich akce. Místní volba služby má přednost. |
| `rules` | ID základní sady. V balíčku jsou pro HTTP `asg-core-v1`, pro poštu `mail-baseline` a pro L4 `l4-baseline`. |
| `additional-rules` | Seznam nejvýše čtyř dalších různých místních sad. Každá musí být na uzlu dostupná. |
| `applications` | Až 64 ID aplikací z [katalogu](#jak-ověřit-které-ochrany-služba-používá). Zahrne kompatibilní ochrany těchto aplikací. |
| `protections` | Až 64 jednotlivých ID ochran. Opakované zařazení stejné ochrany ji nespustí dvakrát. |
| `scan` | `required` vyžaduje kontrolu obsahu, `off` ji vypíná. `operations` vybírá kontrolu podle [operace HTTP](#povolené-operace-http-a-formát-zpráv). |
| `geoip-profile`, `deny-sources` | Odkazy na [zeměpisnou politiku](#přístup-podle-země-původu-ip-adresy) a [skupinu zakázaných sítí](#skupiny-sítí-a-portů). |
| `limits`, `score`, `exceptions`, `reputation` | [Limity přihlášení, skóre a výjimky](#limity-přihlášení-skóre-a-výjimky-z-pravidel) a [reputace zdroje](#jak-reagovat-na-rizikovou-ip-adresu). |
| `smtp` | [Kontroly SMTP](#kontroly-zpráv-a-limity-provozu-smtp) a výběr [hlášení](#odesílání-hlášení-dmarc). |

Výběry v `applications` a `protections` se spojí. Po [nasazení](#kontrola-a-nasazení-změn-konfigurace) ověřte [seznam ochran pro daný port](#jak-ověřit-které-ochrany-služba-používá). Při `scan off` dál platí pravidla protokolu. I v režimu `monitor` může brána odmítnout neplatný vstup.

[Obsah](#digitalasg-042) · [Rejstřík voleb](#rejstřík-voleb)

## Limity přihlášení, skóre a výjimky z pravidel

Pod `profiles <id> limits authentication` zadejte `per-source` a `burst` (1–1 000 000) a `window-s` (1–86 400 sekund). Limit počítá všechny pokusy před ověřením. Pro [blokaci podle výsledku](#společná-blokace-přihlášení-napříč-službami) použijte `login-groups`.

Práh skóre nastavte zvlášť pro požadavek (`score request`) a odpověď (`score response`). Přípustné hodnoty jsou 1 až 1 000 000.

### Výjimka z pravidla HTTP

Pokud jedno pravidlo chybně zachytí konkrétní požadavek, omezte výjimku na příslušnou metodu a cestu v `profiles <id> exceptions <výjimka>`. Profil může mít až 64 výjimek.

| Pole | Význam |
| --- | --- |
| `source`, `rule-id` | Identifikátor zdroje a pravidla. Každý nejvýše 63 ASCII znaků. |
| `service`, `operation` | Podporováno je `http`. Operaci tvoří metoda velkými písmeny a přesná cesta, oddělené mezerou. |
| `reason` | Důvod výjimky v rozsahu 1 až 256 tisknutelných znaků. |
| `expires` | Čas ukončení v UTC ve formátu `YYYY-MM-DDTHH:MM:SSZ`. |

### Jak reagovat na rizikovou IP adresu

Po zapnutí [odběru reputace](#odběr-aktualizací-a-odesílání-událostí) nastavte v `profiles <id> reputation <rozsah>` práh `min-risk` (1–100) a `action`. Rozsah může být `authentication`, `http`, `smtp`, `imap`, `pop3` nebo `l4`.

| Hodnota `action` | Chování |
| --- | --- |
| `log` | Zaznamená shodu. |
| `reject_temporarily` | Dočasné odmítnutí podle možností služby. |
| `reject` | Odmítnutí provozu pro odpovídající rozsah. |

V `show status` ověřte dostupnost a platnost dat. Po vypršení platnosti je brána přestane používat.

[Obsah](#digitalasg-042) · [Rejstřík voleb](#rejstřík-voleb)

## Skupiny sítí a portů

Do `network-groups <id>` zadejte `prefixes` (až 256 různých sítí IPv4 a IPv6 v CIDR) nebo `include` s odkazy na další skupiny. `except` odečte výjimky. Odkazy nesmějí vytvořit cyklus. U samostatných prefixů lze zadat `expires-at` v sekundách od unixové epochy.

```text
set network-groups office prefixes [192.0.2.0/26,2001:db8:20::/48]
set network-groups guests prefixes [192.0.2.32/28]
set network-groups office except [guests]
explain network-groups office 192.0.2.35
```

Adresa `192.0.2.35` leží i v síti hostů. Proto výpis ukáže `member: false`. V `excluded_by` najdete výjimku `guests`. U dočasných omezení použijte `--at` s časem UTC. U XDP kontrola odmítne dočasnou výjimku, po jejímž vypršení by se zákaz musel znovu zapnout.

### Kdy shoda se skupinou znamená zákaz a kdy povolení

| Odkaz | Smysl shody |
| --- | --- |
| [profiles](#výběr-pravidel-v-profilu-ochrany) · `deny-sources` | Skupina zdrojů, na které se vztahuje zákaz. |
| [HTTP](#jména-webů-a-vstupní-porty-http) · `access <vazba>` | Přístupová politika pro danou vazbu. Uvnitř ní vybírá sítě pole `sources`. |
| [TCP nebo UDP](#předávání-spojení-tcp-a-datagramů-udp) · `access-policy` | Skupinu vybírá `sources` v pravidle `allow` nebo `deny` dané politiky. |
| [GeoIP](#přístup-podle-země-původu-ip-adresy) · `except` | Výjimka ze zeměpisného vyhodnocení. |
| [Síťová ochrana](#zapnutí-síťového-filtru-xdp) · `deny-sources` | Zdrojová síť pro kontrolu na vstupu. |

### Skupiny portů

`port-groups` vede samostatné seznamy `tcp` a `udp`. `include` přidává další skupiny, `except` odečítá jejich porty podle transportu. U `other-ports` pro XDP nesmí být výsledek prázdný ani kolidovat s chráněným portem.

```text
set port-groups management tcp [22,8443]
explain port-groups management tcp 8443
```

[Obsah](#digitalasg-042) · [Rejstřík voleb](#rejstřík-voleb)

## Přístup podle země původu IP adresy

Pokud chcete řídit přístup podle země původu IP adresy klienta, nejprve vyberte databázi, potom skupinu zemí a nakonec rozhodnutí pro jednotlivé výsledky. V editoru použijte tyto příkazy.

```text
set geoip-sources <id> <pole> <hodnota>
set country-groups <id> countries <seznam>
set geoip-profiles <id> <pole> <hodnota>
```

### Jak vybrat databázi a skupinu zemí

`geoip-sources` spojuje databázi MMDB s očekávaným otiskem `sha256` v 64 malých hexadecimálních znacích a s maximálním stářím `max-age-hours` v rozsahu 1 až 8 760 hodin. Data musí být dostupná na každém příslušném uzlu. K ověření slouží [geoip inspect](#jak-ověřit-směrování-a-pravidla-bez-odeslání-dat).

`country-groups` obsahuje pod `countries` seznam 1 až 249 jedinečných dvoupísmenných kódů ISO 3166-1 alpha-2 velkými písmeny.

### Jak v geoip-profiles zvolit pravidlo pro každý výsledek

| Pole | Význam |
| --- | --- |
| `source`, `country-group` | Odkaz na zdroj a na skupinu zemí. |
| `mode` | `monitor` pro evidenci, `enforce` pro vynucení. |
| `listed` | Adresa odpovídá zemi ve skupině. |
| `unlisted` | Zjištěná země ve skupině chybí. |
| `unknown` | Databáze je dostupná, ale zemi nelze určit. |
| `unavailable` | Potřebná data nejsou použitelná nebo dostupná. |
| `except` | ID [skupiny sítí](#skupiny-sítí-a-portů) vyňaté z vyhodnocení. |
| `apply-to-mx` | Přepínač pro příjem na MX. Bez výslovného zapnutí se na něj pravidlo nevztahuje. |

Pro každý ze čtyř výsledků vyberte `allow` pro povolení, `reject` pro odmítnutí nebo `defer` pro odklad. Profil se vybírá přes `geoip-profile` v [profilu služby](#výběr-pravidel-v-profilu-ochrany).

[Obsah](#digitalasg-042) · [Rejstřík voleb](#rejstřík-voleb)

## Časová omezení přístupu a limity spojení

### Přístup v pracovní době

Ukázka povolí odesílání pošty přes existující port 587 od pondělí do pátku od 8 do 18 hodin. Rozvrh `business` i pravidla `hours` lze použít u více služeb. Časové pásmo patří rozvrhu, `--at` přijímá UTC.

```text
set schedules business timezone Europe/Prague
set schedules business weekly workdays days [mon,tue,wed,thu,fri]
set schedules business weekly workdays from 08:00
set schedules business weekly workdays until 18:00
set access-policies hours allow open during business
set virtual-ip 192.0.2.10 smtp listen 587 access-policy hours
show schedules business --at 2027-02-14T11:00:00Z
```

V neděli očekávejte `active: false`. V kořeni editoru zkoušíte návrh, přes `run show schedules business` uložený rozvrh. Jednotlivé dny vymezíte přes `dates`, odstávku přes `intervals` s `from` a `until`. `except` odečte výjimky.

U pravidla lze spojit `sources` s `during`, případně `countries` s `geoip-source`. Shoda `deny` má přednost. Musí vyhovět aspoň jedna větev `allow`. K samotným zákazům připojte `allow public all true`.

### Jak omezit počet otevřených spojení

Příklad povolí na webu nejvýše 500 současných spojení, z toho 20 z jedné zdrojové IP.

```text
set concurrency-limits edge resource connections
set concurrency-limits edge total 500
set concurrency-limits edge per-source 20
set virtual-ip 192.0.2.10 http concurrency [edge]
```

Podle služby lze omezit `connections`, `handshakes`, `requests` nebo `sessions`. Obsazenost se počítá na uzlu pro konkrétní instanci služby, u SMTP i podle role.

Po [nasazení limitu](#kontrola-a-nasazení-změn-konfigurace) vyhledejte v `show limits 192.0.2.10 http` položku `edge` v `processes[].rows`. `active` ukazuje obsazená místa. Rostoucí `source_hits` značí odmítnutí kvůli zdroji, i když ještě zbývá celková kapacita. Sledujte i `total_hits`, `prefix_hits` a `network_hits`.

[Obsah](#digitalasg-042) · [Rejstřík voleb](#rejstřík-voleb)

## Společná blokace přihlášení napříč službami

Pokud má neúspěšné přihlášení k poště ovlivnit i přístup na web, přiřaďte službám stejnou skupinu. V pravidlech skupiny zvolte počet chyb a dobu blokace. Brána sčítá potvrzená selhání podle skupiny a skutečné zdrojové IP adresy. `X-Forwarded-For` ji nemění. Blokace může zasáhnout více uživatelů za NAT. Každá skupina počítá odděleně.

### Pět selhání za pět minut

Příklad předpokládá existující IMAP, POP3 a SMTP s rolí `submission`. V editoru připojte jen služby, které provozujete.

```text
set login-policies standard failures 5
set login-policies standard window-s 300
set login-policies standard block-s 900
set login-groups staff policy standard
set virtual-ip 192.0.2.10 smtp login-group staff
set virtual-ip 192.0.2.10 imap login-group staff
set virtual-ip 192.0.2.10 pop3 login-group staff
```

`failures` přijímá 1 až 64, `window-s` 1 až 86 400 sekund a `block-s` 1 až 604 800 sekund. Na webu s [mapováním přihlášení](#pole-http-a-výsledek-přihlášení-přes-web) použijte `http login-group staff`. Přes `http login-groups <operace> <skupina>` lze zvolit jinou skupinu pro konkrétní operaci.

| Služba | Co zvýší počet selhání |
| --- | --- |
| HTTP | Ověřená odpověď JSON s mapovaným výsledkem chybných údajů při stavu 200 nebo 401. Samotný stav 401 nestačí. |
| SMTP submission | Odpověď 535 na `AUTH`. Dočasná chyba 454 ani provoz MX se nezapočítají. |
| IMAP | Odpověď `NO` s `AUTHENTICATIONFAILED` k přihlášení. |
| POP3 | Uplatní blokaci skupiny. Obecné `-ERR` počet nezvýší. |

Po pátém selhání brána 15 minut odmítá nová přihlášení (HTTP 429, SMTP 454, IMAP `NO`, POP3 `-ERR`). Přihlášené relace pokračují. Odmítnuté pokusy lhůtu neprodlouží. Pro četnost všech pokusů před ověřením slouží [místní limit](#limity-přihlášení-skóre-a-výjimky-z-pravidel).

[Obsah](#digitalasg-042) · [Rejstřík voleb](#rejstřík-voleb)

## Jak zjistit příčinu blokace přihlášení

V provozním režimu zadejte `show login-blocks`. Vyhledejte skupinu `group` a zdrojovou adresu `source`. V `windows` najdete průběžné počty chyb, v `blocks` platné blokace. Přiřazení služby ke skupině ověříte v `login_group` pomocí [`explain`](#jak-ověřit-směrování-a-pravidla-bez-odeslání-dat).

```json
{
  "node": "asg01", "revision": 12,
  "used_keys": 1, "max_keys": 4096,
  "windows": [{
    "group": "staff", "source": "198.51.100.27",
    "total": 3, "threshold": 5, "window_s": 300, "block_s": 900,
    "failures": {"smtp": 2, "imap": 1},
    "origins": {"asg01": {"smtp": 2}, "asg02": {"imap": 1}}
  }],
  "blocks": []
}
```

V ukázce `total: 3` zahrnuje dvě chyby SMTP na `asg01` i jednu chybu IMAP na `asg02`. Na obou branách vidíte společný součet. Po dalších dvou selháních v témže okně se řádek přesune do `blocks`. Při `retry_after_s: 720` zbývá 12 minut.

| Pozorování | Co ověřit |
| --- | --- |
| Počty se liší | V [`capabilities.peers`](#stav-clusteru-a-sdílení-dat-mezi-branami) zkontrolujte `connected`, `login-window` a `login_synced`. Porovnejte revize a hodiny. Brána odmítne čas více než dvě sekundy v budoucnosti. |
| `origins_truncated: true` | Rozpis po branách se nevešel do odpovědi. `total` a počty podle protokolu zůstávají úplné. |
| `used_keys` je vyšší než počet řádků | Místo potřebují i probíhající ověření a záznamy o odblokování. Při vyčerpání kapacity brána chráněná přihlášení dočasně odmítá. |

Brány rozhodují místně a změny sdílejí asynchronně. Při zpoždění může do sloučení oken projít více pokusů. Po ztrátě všech kopií v paměti se počítá znovu.

### Jak odblokovat jednu adresu ve skupině

Na aktivní bráně použijte `clear login-blocks staff 198.51.100.27`. `propagation: "asynchronous"` potvrzuje místní odblokování. Ověřte výsledek na obou branách. Příkaz `commit` není potřeba.

[Obsah](#digitalasg-042) · [Rejstřík voleb](#rejstřík-voleb)

## Směrování webu a přesměrování na HTTPS

Brána vybírá službu podle adresy a portu, ověří jméno webu a pravidla pro požadavek. K cílovému serveru předá povolený požadavek. [Jiný cíl pro část webu](#jiný-cílový-server-pro-část-webu) můžete vybrat podle cesty.

![Povolený HTTP požadavek pokračuje na backend. Odmítnutý požadavek končí u služby na virtuální adrese.](assets/smerovani-http.svg)

### Jména webů a vstupní porty HTTP

Pro [první web](#první-web-s-https) nastavte pod `virtual-ip <vip> http` povolená jména `hosts`, profil `profile` a porty. Pro další web na jiném portu stejné adresy použijte `virtual-ip <vip> http-instances <id>`. Instance mají vlastní porty, `backend`, `process-group` a volitelné přepsání `filter-mode`. `enabled false` službu vypne.

| Volba u `listen <port>` | Zpracování |
| --- | --- |
| `transport tls` | HTTPS včetně HTTP/2. Certifikát musí pokrývat všechna jména v `hosts`. `http3 true` přidá QUIC na stejném UDP portu. |
| `transport plain` | HTTP/1.1 bez šifrování. |
| `redirect 443` | Místní odpověď 308 na HTTPS port stejné instance. |

### Přesměrování na HTTPS

K [příkladu HTTPS](#první-web-s-https) přidejte `set virtual-ip 192.0.2.10 http listen 80 redirect 443`. Klient při následování 308 zachová metodu i tělo. Data již odeslaná po HTTP zůstávají na prvním úseku nešifrovaná.

Pro výběr jen některých URL použijte na portu 80 místo plošného přesměrování `transport plain` a na službě `redirect port 443` a `redirect objects [admin]`. Pokud cesta přesně odpovídá probíhajícímu ověření ACME HTTP-01, má toto ověření přednost.

[Obsah](#digitalasg-042) · [Rejstřík voleb](#rejstřík-voleb)

## Úprava hlaviček požadavků a odpovědí HTTP

Pro úpravy hlaviček vytvořte jeden profil a přiřaďte ho požadovaným webům. Například následující příkazy doplní v odpovědi hlavičku `X-Content-Type-Options`, pokud ji server neposlal.

```text
set header-profiles browser response if-absent X-Content-Type-Options nosniff
set virtual-ip 192.0.2.10 http header-profile browser
```

### Volby profilu hlaviček

```text
set header-profiles <id> alt-svc <režim>
set header-profiles <id> alt-svc-max-age-s <sekundy>
set header-profiles <id> <směr> set <hlavička> <hodnota>
set header-profiles <id> <směr> if-absent <hlavička> <hodnota>
set header-profiles <id> <směr> remove <seznam>
```

Směr `request` upravuje hlavičky před odesláním backendu, `response` upravuje hlavičky odpovědi pro klienta. Obě části mají stejná pravidla.

| Pole | Význam |
| --- | --- |
| `set` | Nastaví pevnou hodnotu hlavičky a nahradí předchozí hodnotu. |
| `if-absent` | Doplní hlavičku pouze při její nepřítomnosti. |
| `remove` | Odstraní uvedené názvy hlaviček. |
| `alt-svc` | `auto` řídí nabídku alternativního transportu podle služby, `off` ji vypne, `clear` žádá klienta o vymazání uložené nabídky. |
| `alt-svc-max-age-s` | Doba platnosti automatické nabídky od 0 do 604 800 sekund. |

V každém vyplněném směru zadejte 1 až 32 úprav. Názvy se porovnávají bez ohledu na velikost písmen. Stejné jméno nesmí současně patřit do více úprav. Hodnota obsahuje 1 až 4 096 tisknutelných znaků ASCII bez bílých znaků na okrajích.

Některé hlavičky si brána vyhrazuje pro směrování, oddělení zpráv, ověřování a přenos údajů klienta. Mezi vyhrazené hlavičky patří i `X-DASG-Verification`, `grpc-*`, `x-grpc-web` a názvy končící na `-bin`. U služby SOAP zachovejte řízení akce v [kontrolním profilu](#kontrola-obsahu-rest-soap-a-graphql).

[Obsah](#digitalasg-042) · [Rejstřík voleb](#rejstřík-voleb)

## Výběr požadavků a cílového serveru HTTP

Výběr požadavků v `request-objects` můžete použít pro směrování na jiný server i pro přísnější kontroly.

V `http-policies <id>` spojte `operations`, [`contract`](#ochrana-api-podle-specifikace-openapi) nebo další politiky přes `include`. V `bindings` každému výběru přiřaďte kontroly. Na službě s `scan operations` zvolte `policy` nebo vlastní operace.

| Pole v `bindings <vazba>` | Co vybere |
| --- | --- |
| `object` nebo `operation` | Výběr podle `request-objects` nebo ID operace. |
| `policy` | [Bezpečnostní politika](#přístup-k-webu-a-limity-požadavků-http). |
| `inspection` | [Profil kontroly obsahu](#kontrola-obsahu-rest-soap-a-graphql). |

Vyberte `policy`, `inspection` nebo obojí. Přístup řídí `access <vazba> <politika>` u služby.

### Podmínky pro výběr požadavků v request-objects

| Pole | Podmínka |
| --- | --- |
| `host` | Shoda s povoleným jménem HTTP. |
| `method` | Metoda HTTP zapsaná velkými písmeny. |
| `path` | Přesná cesta požadavku. |
| `subtree` | Výběr podstromu cesty. S `path` se vzájemně vylučuje. |
| `any-of`, `all-of` | Zadejte alespoň jeden odkaz. U `any-of` stačí jedna shoda, u `all-of` musí vyhovět všechny. |

Výjimky přidejte přes `except` a ověřte je pomocí [`explain`](#jak-ověřit-směrování-a-pravidla-bez-odeslání-dat).

### Jiný cílový server pro část webu

Příklad pošle `/admin` i `/admin/users` na existující backend `admin-servers`. Cesta `/administrator` do výběru nepatří.

```text
set request-objects admin subtree /admin
set http-routes portal rules management object admin
set http-routes portal rules management backend-slot management
set virtual-ip 192.0.2.10 http routes portal
set virtual-ip 192.0.2.10 http targets management admin-servers
```

V [`explain`](#jak-ověřit-směrování-a-pravidla-bez-odeslání-dat) porovnejte `routing_rule`, `rewritten_path` a `backend` pro obě cílové služby. Pro přepis začátku cesty slouží `replace-prefix`.

[Obsah](#digitalasg-042) · [Rejstřík voleb](#rejstřík-voleb)

## Ochrana API podle specifikace OpenAPI

### Jak načíst nebo změnit kontrakt API

Kontrakt je seznam operací, které brána převezme z popisu API. Připravte specifikaci OpenAPI ve formátu JSON s místními odkazy. V příkladu má API operaci `create`, pro kterou nastavíte limit požadavku 4 096 bajtů. Použijte web určený pro toto API.

```text
import openapi orders /root/orders.json
set profiles web scan operations
set security-policies small-order max-request-bytes 4096
set http-policies shop contract orders
set http-policies shop bindings write operation create
set http-policies shop bindings write policy small-order
set virtual-ip 192.0.2.10 http policy shop
```

Další import pod stejným ID nahradí kontrakt v návrhu. Zkontrolujte `accepted` a seznam přidaných, změněných a odebraných operací. Odstraníte-li používanou operaci, upravte závislé vazby v témže návrhu.

### Které operace API zatím zůstaly bez ochrany?

```text
show api-contracts orders summary
show api-contracts orders operations
show api-contracts orders operation create
show api-contracts orders unprotected
show http-policies shop tree
show http-policies shop references
```

`unprotected` ukáže operace bez požadovaného pokrytí alespoň na jednom hostiteli. Přes `tree` dohledejte původ operace a přes `references` služby, které změna zasáhne. V kořeni editoru příkazy čtou návrh, `run show …` uloženou konfiguraci.

Jeden kontrakt pojme až 10 000 operací. Politiky lze skládat pomocí `include` do hloubky 16. Ve výsledku může být až 25 000 operací a 4 096 vazeb. Konflikt stejné metody a cesty vyřešte v definicích. Pořadí v seznamu nerozhoduje.

Po [kontrole a nasazení konfigurace API](#kontrola-a-nasazení-změn-konfigurace) vyzkoušejte běžný požadavek a ověřte, že brána odmítne požadavek nad nastaveným limitem.

[Obsah](#digitalasg-042) · [Rejstřík voleb](#rejstřík-voleb)

## Přístup k webu a limity požadavků HTTP

Pro omezení velikosti nebo počtu požadavků nastavte v `security-policies <id>` vlastní kontroly nebo připojte další politiky přes `include`. [Vazba HTTP](#výběr-požadavků-a-cílového-serveru-http) určí, na které požadavky se použijí.

| Pole | Účinek |
| --- | --- |
| `access-slot` | Jméno vazby `access` u služby HTTP. |
| `concurrency` | Odkazy na [limity souběhu](#časová-omezení-přístupu-a-limity-spojení) pro `requests`. |
| `max-request-bytes` | Nejvyšší velikost požadavku v bajtech. |
| `limit` | ID pravidla z `request-limits`. |
| `mode` | `monitor` nebo výchozí `enforce` pro místní kontroly. Vložené politiky si ponechají vlastní režim. U shodných kontrol rozhoduje přísnější. |

V `request-limits <id>` určete počet požadavků z jednoho zdroje `per-source`, délku intervalu `window-s` (1 až 86 400 sekund) a počet požadavků povolených v krátké špičce `burst`. Oba počty mají rozsah 1 až 1 000 000. [Neúspěšná přihlášení](#společná-blokace-přihlášení-napříč-službami) mají vlastní limity.

### Co uvidí uživatel při překročení limitu

Chcete-li návštěvníkovi nabídnout možnost pokračovat, přidejte ve stejné politice k `limit` volbu `challenge confirm` (tlačítko) nebo `challenge question` (součet). Použijte přesnou cestu `GET` s požadavkem `empty` a odpovědí `html` bez inspekce, přihlášení a schématu polí. Nekombinujte výzvy ani stejný limit s přímým zamítnutím. V [explain](#jak-ověřit-směrování-a-pravidla-bez-odeslání-dat) ověřte `plan.challenge`.

V režimu `monitor` brána překročení limitu zaznamená. V režimu `enforce` vrátí HTTP 429. Výzvu připojí při navigaci bez autorizace s `text/html`, `Sec-Fetch-Mode: navigate` a `Sec-Fetch-Dest: document`. Klient potřebuje JavaScript a cookies. Má jeden pokus do 60 sekund.

Po HTTP 204 načte prohlížeč stránku znovu. Cookie `__Host-dasg-verified` platí pět minut pro zdroj, místní adresu a port, hostitele a operaci. Směrujte klienta na stejnou bránu. Proces udrží 4 096 záznamů, 256 na IP a 16 otevřených výzev na IP. Plná tabulka znamená HTTP 503.

[Obsah](#digitalasg-042) · [Rejstřík voleb](#rejstřík-voleb)

## Kontrola obsahu REST, SOAP a GraphQL

V `inspection-profiles <id>` vyberte `kind` a pole daného druhu. Profil přiřaďte přes `inspection` ve [vazbě HTTP](#výběr-požadavků-a-cílového-serveru-http).

| `kind` | Nastavení |
| --- | --- |
| `rest` | `routes` obsahuje 1 až 64 dvojic metody a cesty. Volitelný `status` pro odpověď s tělem může být 200 až 203 nebo 207 až 299. |
| `soap` | `version` je `1.1` či `1.2`. Zadejte `namespace` aplikace a přes `actions <operace>` přiřaďte 1 až 64 různých URI akcí. |
| `graphql` | Nastavte `max-depth` (1 až 16), `max-aliases` (0 až 64), `max-fields` (1 až 256) a 1 až 64 položek `queries`. |

### Dotazy GraphQL

Pro operaci `POST` s přesnou cestou zvolte požadavek `graphql` a odpověď `json`.

```text
set inspection-profiles <profil> queries <jméno> "<text-dotazu>"
set http-policies <politika> bindings <vazba> inspection <profil>
```

Jednořádkový dotaz do 8 192 bajtů musí mít stejné jméno jako položka `queries`. Jména dotazů i proměnných mají 1 až 64 písmen ASCII, číslic nebo podtržítek. Nesmějí začít číslicí ani dvěma podtržítky. Použijte všechny deklarované proměnné, nejvýše 32.

| Typ | Povolená hodnota v JSON |
| --- | --- |
| `Int` | Celé číslo od −2 147 483 648 do 2 147 483 647. |
| `Float` | Konečné číslo včetně celého. |
| `Boolean` | `true` nebo `false`. |
| `String` | Text do 1 024 bajtů UTF-8 bez řídicích znaků. |
| `ID` | Stejný text jako u `String` nebo celé číslo s absolutní hodnotou do 9 007 199 254 740 991. |

Znak `!` u typu vyžaduje hodnotu odlišnou od `null`. U číselných hodnot `Int` a `ID` vynechte exponent i desetinnou část. Tělo `application/json` do 16 KiB obsahuje `operationName` a `query` přesně včetně mezer. Objekt `variables` vynechte bez deklarací, u samých volitelných hodnot jej můžete vynechat. Klíče musejí být jedinečné a známé.

Povoleny jsou jen pojmenované dotazy bez výchozích hodnot, seznamů, vstupních objektů, vlastních typů, fragmentů, direktiv, introspekce a dávek.

[Obsah](#digitalasg-042) · [Rejstřík voleb](#rejstřík-voleb)

## Povolené operace HTTP a formát zpráv

```text
set http-policies <politika> operations <id> <pole> <hodnota>
set virtual-ip <vip> http operations <id> <pole> <hodnota>
set virtual-ip <vip> http-instances <instance> operations <id> <pole> <hodnota>
```

Pro `scan operations` zadejte 1 až 25 000 povolených operací. Každá určuje formát požadavku i odpovědi. Pole v tabulce patří pod `operations <id>`.

| Pole | Význam |
| --- | --- |
| `host` | U místní operace povinné jméno z `hosts`. Sdílená operace přebírá hostitele služby a toto pole vynechává. |
| `operation` | Metoda HTTP velkými písmeny a cesta v jednom řetězci oddělené mezerou. |
| `request` | Tělo požadavku. `empty`, `form`, `json`, `file`, `message`, `multipart`, `graphql`, `soap`, `dav`, `websocket` nebo `grpc`. |
| `response` | Tělo odpovědi. `empty`, `html`, `soap`, `json`, `file`, `dav`, `websocket` nebo `grpc`. |
| `access-slot` | Jméno vazby na [přístupovou politiku](#výběr-požadavků-a-cílového-serveru-http) služby. |
| `multipart-field` | Název jediného souborového pole u `multipart`. Při vynechání se používá `file`. |
| `webrtc` | ID [profilu WebRTC](#jak-povolit-zvuk-obraz-a-data-při-signalizaci-webrtc) pro příslušnou operaci signalizace. |
| `query-fields`, `fields`, `response-fields` | [Schémata polí](#pole-http-a-výsledek-přihlášení-přes-web) pro dotaz, tělo požadavku a odpověď. |
| `authentication` | [Mapování](#pole-http-a-výsledek-přihlášení-přes-web) účtu a výsledku přihlášení. |

Cesta REST může končit segmentem `{id}` pro nezáporné číslo do rozsahu 32 bitů bez nadbytečných nul. Jen DAV dovoluje výběr podstromu zakončením `/**`. DAV, SOAP, WebSocket a [gRPC](#volání-grpc-a-signalizace-webrtc) vyžadují stejný typ v obou směrech. [GraphQL](#dotazy-graphql) vyžaduje odpověď JSON.

[Obsah](#digitalasg-042) · [Rejstřík voleb](#rejstřík-voleb)

## Volání gRPC a signalizace WebRTC

Pro [operaci HTTP](#povolené-operace-http-a-formát-zpráv) zadejte `operation` ve tvaru `"POST /shop.Orders/Get"` a `request` i `response` nastavte na `grpc`. U místní operace vyberte `host` z `hosts`. Použijte názvy ASCII, balíček je volitelný. Vynechte parametry dotazu, schémata polí a přihlášení.

Klient i [backend](#cílový-server-a-šifrování-spojení-k-němu) musí používat HTTP/2 přes TLS. Brána otevírá pro každé volání samostatné spojení k cíli.

| Vlastnost | Omezení |
| --- | --- |
| Obsah | `application/grpc` nebo `application/grpc+proto`. Jedna nekomprimovaná zpráva do 1 MiB v každém směru. |
| Kontrola | Rámování, metadata a konečný stav. Bez kontroly polí Protobuf, streamování a gRPC-Web. |
| Metadata | Nejvýše 100 polí a 32 KiB včetně režie 32 bajtů na pole. |
| Trvání | 120 sekund na volání, 30 sekund na dílčí přenos. Do `grpc-timeout` se počítá i příjem, kontroly a navázání spojení. |

`grpc-timeout` přijímá 1 až 8 číslic kladné hodnoty a jednotku `H`, `M`, `S`, `m`, `u` nebo `n`. Při vypršení lhůty klienta může brána vrátit `grpc-status` 4, u spojení k cíli HTTP 504. Brána volání sama neopakuje. Před opakováním ověřte, zda backend operaci už neprovedl.

### Jak povolit zvuk, obraz a data při signalizaci WebRTC

V [operaci WebSocket](#povolené-operace-http-a-formát-zpráv) přiřaďte přes `webrtc` profil pro signalizaci. V `webrtc-profiles <id>` povolte alespoň jeden typ z `audio`, `video` a `data-channels`. Přepínač `relay-only` omezí kandidáty na přenos přes relay.

Zadejte oba limity, `max-media` pro 1 až 16 popisů médií a `max-candidates` pro 1 až 128 kandidátů. Brána podporuje až 64 profilů. Přenos médií zajistěte samostatně.

[Obsah](#digitalasg-042) · [Rejstřík voleb](#rejstřík-voleb)

## Pole HTTP a výsledek přihlášení přes web

U [operace HTTP](#povolené-operace-http-a-formát-zpráv) určete, která pole smí klient poslat a co smí vrátit server. Cesty níže patří za `operations <id>`.

```text
query-fields <název> <pole> <hodnota>
fields <název> <pole> <hodnota>
response-fields <název> <pole> <hodnota>
authentication <pole> <hodnota>
```

`query-fields` vymezuje parametry URL. Bez této mapy se dotaz nepovolí. U GET a HEAD musí být tělo prázdné, u POST lze kombinovat dotaz s `empty`, `form`, `json` nebo `multipart`. `fields` popisuje formulář či vstupní JSON, `response-fields` výstupní JSON. Mapa obsahuje nejvýše 128 názvů.

| Pole schématu | Význam |
| --- | --- |
| `kind` | `text` pro text, `token` pro neprázdný token, `unsigned` pro nezáporné celé číslo nebo `boolean` pro logickou hodnotu. |
| `required` | Přepínač povinné přítomnosti pole. |
| `min`, `max` | Dolní a horní mez délky v bajtech nebo číselné hodnoty. U `boolean` se nepoužívají. |
| `inspect` | Výslovné zpřístupnění necitlivého textu pravidlům. Vyžaduje `max` od 1 do 65 536 bajtů. |

Součet maxim kontrolovaných textů nesmí překročit 65 536 bajtů pro dotaz s tělem dohromady. Odpověď má samostatný stejný rozpočet. Pole s hesly a jinými tajnými údaji do kontroly nezahrnujte.

### Jak rozpoznat úspěšné a chybné přihlášení

V `authentication` určete pole s účtem a výsledek, podle kterého brána [započítá neúspěšné přihlášení](#společná-blokace-přihlášení-napříč-službami).

`login-field` odkazuje na povinné textové pole `login`, `user`, `username`, `email` nebo `account` s maximem 1 až 320 bajtů. `result-field` odkazuje na povinný token odpovědi s maximem 1 až 64 bajtů. `success` a `invalid-credentials` určují dva různé tokeny pro úspěch a chybné údaje.

[Obsah](#digitalasg-042) · [Rejstřík voleb](#rejstřík-voleb)

## Směrování pošty a přístup ke schránkám

Na jedné adrese rozlište doručování mezi servery (MX), odesílání přihlášených uživatelů (submission) a čtení pošty (IMAP a POP3).

![Doručení na MX, odeslání přes submission a přístup ke schránce vybírají samostatné cílové porty na backendu.](assets/smerovani-posta.svg)

### SMTP, IMAP a POP3

Příklad nastavuje vstupní porty u existujících poštovních služeb s certifikátem, [profilem ochrany](#výběr-pravidel-v-profilu-ochrany) a [cílovým serverem](#cílový-server-a-šifrování-spojení-k-němu). Zadejte jen porty, které chcete provozovat. U SMTP vyberte roli pro každý port.

```text
edit virtual-ip 192.0.2.10
set smtp listen 25 transport starttls
set smtp listen 25 role mx
set smtp listen 587 transport starttls
set smtp listen 587 role submission
set imap listen 993 transport tls
set pop3 listen 995 transport tls
top
```

U každé služby vyberte `profile`, případně `backend`, `tls-profile`, `filter-mode`, `process-group` a [`login-group`](#společná-blokace-přihlášení-napříč-službami).

Na cílovém serveru odpovídá roli MX větev `smtp`. Přijímané domény určete v `domains`. Odesílání klientů používá `submission`. IMAP a POP3 mají vlastní cílové porty.

`tls` šifruje od začátku. Při `starttls` (SMTP a IMAP) či `stls` (POP3) se klient běžně přihlašuje až po přechodu na TLS. Při `plain` nebo `allow-plain-auth true` může klient odeslat heslo nešifrovaně.

[Obsah](#digitalasg-042) · [Rejstřík voleb](#rejstřík-voleb)

## Přihlášení k poštovnímu serveru

| Služba | Co ověřit na poštovním serveru |
| --- | --- |
| SMTP MX | Doručování mezi servery probíhá bez přihlášení klienta. |
| SMTP submission | Po TLS musí `EHLO` nabízet `AUTH PLAIN`. Po `STARTTLS` klient zopakuje `EHLO`. |
| IMAP | Po TLS musí fungovat `CAPABILITY`. Přihlášení `LOGIN` je dostupné, pokud je backend nezakázal. `AUTHENTICATE PLAIN` musí backend nabídnout. |
| POP3 | Po TLS musí `CAPA` nabízet alespoň `USER` nebo `SASL PLAIN`. Pro [přechod na TLS](#směrování-pošty-a-přístup-ke-schránkám) musí před zahájením šifrování nabízet `STLS`. |

Při SASL `PLAIN` musí být jméno i heslo neprázdné řetězce UTF-8 bez řídicích znaků. Autorizační identitu ponechte prázdnou nebo ji zadejte přesně shodnou s přihlašovaným účtem. Brána odmítne přihlášení za jiného uživatele.

### Volba metody v POP3

Po TLS brána nabídne jen metody podporované cílem. Nepodporuje `APOP`, jiné mechanismy SASL než `PLAIN` ani `PIPELINING`.

- Příkaz `PASS` lze poslat až po kladné odpovědi na `USER`. Mezi příkazy nelze zahájit `AUTH`.
- `AUTH PLAIN` přijímá úvodní odpověď v příkazu nebo po výzvě. Na odpověď po výzvě platí 60 sekund a 4 096 bajtů před ukončením řádku.
- Po odmítnutí přihlášení backendem lze začít znovu. Po pěti odmítnutích napříč oběma metodami brána relaci ukončí.

Pokus zahajuje SMTP `AUTH`, IMAP `LOGIN` nebo `AUTHENTICATE` a POP3 `USER` nebo `AUTH`. Pokračování SASL ani `PASS` další pokus nepřidají. Pro [společnou blokaci](#společná-blokace-přihlášení-napříč-službami) se počítá až potvrzené selhání.

### Výměna klíče pro příjem pošty s DANE

Pod `smtp dane` nastavte `host` na celé jméno MX a `previous-ttl-s` na předchozí TTL záznamu. `rotate-to` určuje, který nový pár certifikátu a klíče má brána po výměně použít. Před návratem MX do provozu ověřte, že certifikát předložený po STARTTLS odpovídá veřejnému záznamu TLSA.

[Obsah](#digitalasg-042) · [Rejstřík voleb](#rejstřík-voleb)

## Kontroly zpráv a limity provozu SMTP

```text
set profiles <profil> smtp <pole> <hodnota>
set profiles <profil> smtp dnsbl <zóna> <seznam>
```

Číselné limity v [profilu pošty](#výběr-pravidel-v-profilu-ochrany) začínají na 1. Minutové limity platí pro zdrojovou IP, předpona `account-` je vztahuje na přihlášený účet.

| Pole | Význam a horní mez |
| --- | --- |
| `greeting-wait-ms` | Čekání před úvodním pozdravem, nejvýše 5 000 ms. |
| `command-sync` | Přepínač kontroly pořadí příkazů a odpovědí. |
| `chunking` | Povolí nabídku CHUNKING a příjem přes BDAT. |
| `max-errors`, `max-nonmail` | Počet chyb a příkazů mimo doručování v relaci, nejvýše 4 096. |
| `max-rejected-rcpt`, `max-mail` | Odmítnutí příjemci a příkazy MAIL v relaci, nejvýše 4 096. |
| `mail-per-minute`, `account-mail-per-minute` | Příkazy MAIL, nejvýše 100 000 za minutu. |
| `rcpt-per-minute`, `account-rcpt-per-minute` | Příjemci, nejvýše 1 000 000 za minutu. |
| `data-kib-per-minute`, `account-data-kib-per-minute` | Objem dat, nejvýše 100 000 000 KiB za minutu. |
| `greylist-delay-s` | Doba odkladu při greylistingu do 3 600 sekund. |
| `dnsbl` | Nejvýše čtyři DNS zóny malými písmeny. Každá uvádí 1 až 16 různých návratových adres ze sítě 127/8. |
| `defer-score` | Při dosažení tohoto skóre brána doručení odloží. Nejvýše 15. |
| `antispam` | Název profilu Rspamdu pro příjem na MX. |
| `dmarc-report-profile` | Odkaz na [profil DMARC](#odesílání-hlášení-dmarc) při příjmu MX. |

Je-li na branách dostupná integrace s Rspamdem, nastavte práh `antispam-profiles <id> rspamd-defer-score` (1 až 1 000). Profil přiřaďte příkazem `set profiles <profil> smtp antispam <id>`.

V `smtp-routes` zvolte pro `role mx` doménu příjemce `recipient-domain` a jméno cíle `backend-slot`. U služby nastavte `routes <id>` a `targets <slot> <backend>`. Ověřte, že server doménu přijímá.

[Obsah](#digitalasg-042) · [Rejstřík voleb](#rejstřík-voleb)

## Odesílání hlášení DMARC

Chcete-li odesílat souhrnná hlášení DMARC o přijaté poště, připravte nejprve [odchozí SMTP](#odchozí-server-smtp-pro-hlášení-dmarc) a jeho jméno uveďte v `relay-profile`.

```text
set dmarc-report-profiles <id> <pole> <hodnota>
set profiles <profil> smtp dmarc-report-profile <id>
```

Druhý příkaz přiřadí hlášení profilu pro příjem na MX. Po [nasazení](#kontrola-a-nasazení-změn-konfigurace) ověřte v `show status`, že `dmarc_reports` přijímá záznamy.

| Pole | Rozsah | Výchozí |
| --- | --- | --- |
| `organization`, `contact` | Organizace do 128 bajtů a kontaktní e-mail | — |
| `submitter`, `relay-profile` | Úplné DNS jméno odesílajícího systému a ID profilu SMTP | — |
| `interval-s` | 60 až 86 400 sekund, musí dělit den beze zbytku | 86 400 |
| `max-destinations` | 1 až 8 cílů | 4 |
| `queue-limit` | 1 až 1 024 položek ve frontě | 512 |
| `retention-hours` | 1 až 168 hodin uchování | 72 |
| `retry-s` | 10 až 3 600 sekund mezi pokusy | 300 |
| `max-attempts` | 1 až 20 pokusů | 8 |
| `ruf-enabled` | Jednotlivá hlášení selhání | vypnuto |
| `ruf-max-per-minute` | 1 až 120 hlášení za minutu | 10 |

Před zapnutím `ruf-enabled` ověřte, které údaje smějí opustit vaši síť.

### Odchozí server SMTP pro hlášení DMARC

V `smtp-relay-profiles <id>` nastavte `address` (IP nebo DNS jméno mimo vlastní služby), `port` (1 až 65 535), obálkového odesílatele `sender` a případně `secret-ref` s odkazem na přihlašovací údaje.

Odchozí SMTP vyžaduje ověřené TLS. Zvolte `tls-mode implicit` nebo `tls-mode starttls`, [`tls-profile`](#profily-tls-a-výběr-certifikátu), jméno pro ověření certifikátu `tls-name` a `trust` (`system` nebo ID svazku důvěry). Lze vytvořit po 64 profilech SMTP a DMARC.

[Obsah](#digitalasg-042) · [Rejstřík voleb](#rejstřík-voleb)

## Předávání spojení TCP a datagramů UDP

![TCP může přenášet původní datový proud nebo ukončit klientské TLS. UDP sleduje relaci a omezuje velikost zpráv.](assets/smerovani-l4.svg)

Pro obecné služby TCP a UDP zvolte vstupní a cílový port (1 až 65 535). Brána přenáší data aplikace bez kontroly jednotlivých příkazů nebo souborů. Pro web a poštu využijte kontroly příslušného protokolu.

### Jak předat spojení SSH na jiný server

Příklad přidá k [existující VIP](#virtuální-ip-adresa-a-služby-na-ní) službu `ssh`. Klient se připojí na port 2222, brána předá spojení na port 22 serveru `jump`. Přístup povolte jen z vybrané sítě. Příklad používá [skupinu `office`](#skupiny-sítí-a-portů), kterou nejdřív vytvořte.

```text
set profiles tunnel filter-mode enforce
set profiles tunnel rules l4-baseline
set profiles tunnel scan off
set backend jump address 192.0.2.40
set tcp-services ssh listen-port 2222
set tcp-services ssh backend-port 22
set tcp-services ssh policy tunnel
set tcp-services ssh tls-mode pass-through
set access-policies staff allow office sources office
set virtual-ip 192.0.2.10 tcp-services ssh backend jump
set virtual-ip 192.0.2.10 tcp-services ssh access-policy staff
```

Cílový server přiřaďte na VIP. Díky tomu stejnou službu `ssh` využijete i na jiné adrese s jiným cílem. Při vytvoření prázdné vazby `set virtual-ip 192.0.2.10 tcp-services ssh {}` služba převezme výchozí cíl VIP.

V editoru ověřte rozhodnutí pro zdroj v síti `office` i pro adresu mimo ni. Pak [zkontrolujte a nasaďte návrh](#kontrola-a-nasazení-změn-konfigurace).

```text
explain 192.0.2.10 tcp 2222 --source 192.0.2.3
explain 192.0.2.10 tcp 2222 --source 198.51.100.27
```

[Obsah](#digitalasg-042) · [Rejstřík voleb](#rejstřík-voleb)

## Limity spojení TCP a relací UDP

V `tcp-services <id>` nebo `udp-services <id>` nastavte `listen-port`, `backend-port` a `policy` s pravidly `l4-baseline` a `scan off`. Volitelně určete `filter-mode` a `process-group`. U cíle zadejte IP adresu, pro UDP vypněte `probe-on-commit`.

### Jak omezit souběžná spojení a relace

Bez vlastního limitu platí na portu následující hodnoty.

| Co brána počítá | Celkem | Z jedné IP | Doba nečinnosti `idle-timeout-s` |
| --- | ---: | ---: | --- |
| Spojení TCP | 512 | 32 | 1 až 8 192 s, výchozí 300 s |
| Relace UDP | 256 | 32 | 1 až 4 096 s, výchozí 30 s |

Pro vlastní limit použijte `concurrency-limits`. U TCP nastavte `resource connections`, u UDP `resource sessions`. Příklad omezuje [spojení SSH](#předávání-spojení-tcp-a-datagramů-udp) na 40 celkem a 4 z jedné zdrojové adresy.

```text
set concurrency-limits shell resource connections
set concurrency-limits shell total 40
set concurrency-limits shell per-source 4
set virtual-ip 192.0.2.10 tcp-services ssh concurrency [shell]
```

Po nasazení zkontrolujte obsazenost na bráně příkazem `show limits 192.0.2.10 l4`. Je-li na portu zapnutý [filtr XDP](#zapnutí-síťového-filtru-xdp), zkontrolujte také `show xdp metrics 192.0.2.10 tcp 2222`. Rychlost příchozího provozu omezíte na daném portu odkazem `ingress-limit`.

### Šifrování TCP a velikost datagramů UDP

- **TCP** – `tls-mode pass-through` předá původní datový proud. Při `tls-mode terminate` ukončí TLS brána. Nastavte `backend-tls required` pro další šifrované spojení nebo `off` pro nešifrovaný přenos k cíli. Klientský `tls-profile` je volitelný.
- **UDP** – `max-datagram` povolí 1 až 16 384 bajtů (výchozí 4 096). `max-amplification` omezí odpověď na 1 až 16násobek velikosti dotazu (výchozí 1). Další datagram stejné relace neobsadí nové místo.

[Obsah](#digitalasg-042) · [Rejstřík voleb](#rejstřík-voleb)

## Záznamy brány a serveru ke zranitelnosti CVE

Ke konkrétní zranitelnosti označené číslem CVE může brána přiřadit vlastní pozorování i hlášení z cílového serveru. O odmítnutí provozu rozhodují pravidla služby. Každá větev pojme až 128 objektů.

| Větev | Nastavení |
| --- | --- |
| `cve-profiles <id>` | `application`, `detector`, kladné `detector-version` a 1 až 8 různých `cves`. Volitelně `rule` ve tvaru `<zdroj>/<id-pravidla>` a `window-seconds` 1 až 86 400 (výchozí 300). |
| `cve-sources <id>` | `application` a existující `backend`. |
| `cve-bindings <id>` | `virtual-ip`, `profile`, až osm různých `sources`, `host` a `operation` aktivní služby HTTP. |

Vazba vyžaduje pravidlo, operaci nebo zdroj. Detektor nesmí mít duplicitní rozsah. Po rozvinutí vazeb lze přiřadit nejvýše 256 CVE.

### Jak importovat událost CVE z cílového serveru

Před `request cve import <soubor>` ověřte původ dat. Soubor JSON do 4 096 bajtů obsahuje `v` s hodnotou 1, aktuální revizi `revision` a objekt `event`.

| Pole v `event` | Obsah |
| --- | --- |
| `id` | Jedinečné ID události, 32 malých šestnáctkových znaků. |
| `at` | Sekundy od unixové epochy, nejvýše pět sekund do budoucna. |
| `source`, `binding` | ID zdroje a ID vazby, která ho povoluje. |
| `cve`, `evidence` | CVE z profilu a `indicator` (příznak) nebo `confirmed` (doložený dopad). |
| `observation` | Volitelné ID pozorování ve formátu `id` s odlišnou hodnotou. |

V [`show cve`](#jak-ověřit-které-ochrany-služba-používá) znamená `same_window` v `links` časovou shodu pro danou vazbu, cíl, revizi a CVE. Časová shoda sama o sobě dopad nedokládá. K jeho potvrzení potřebujete přímou vazbu na přijatý požadavek.

Přehled obsahuje až 128 pozorování a 128 událostí za 24 hodin. `dropped` značí ztráty ve službách, `evicted` záznamy vytlačené kapacitou.

[Obsah](#digitalasg-042) · [Rejstřík voleb](#rejstřík-voleb)

## Směrování provozu mezi více branami

![Dvě brány se společnou adresou, odděleným řízením a volitelným přímým spojem](assets/cluster.svg)

Vstupní síť vybere bránu pro nové spojení. Pro stejnou relaci zachovejte stejnou cestu. Obě brány potřebují [vazbu VIP](#přiřazení-adresy-k-rozhraní-na-každé-bráně), dosažitelný cíl a při ukončení TLS platný certifikát. Při výpadku původní brány se klient připojuje znovu.

- **Řízení clusteru** přenáší revize a členství. Přijaté brány se stejnou revizí si po [dohodě na společných funkcích](#stav-clusteru-a-sdílení-dat-mezi-branami) předávají i potvrzená selhání přihlášení.
- **Přímý spoj** může vrátit TCP paket na původní funkční bránu, když se během relace změní cesta. Stav přihlášené aplikace zůstává u původního procesu. [Podmínky předávání](#předávání-tcp-mezi-branami) ověřte před údržbou.

### Směrovací volby BGP

V balíčku 0.42 agent nespouští BGP ani BFD. Ponechte `advertise off` a směrujte v okolní síti. Stav dostupného směrování ukáže `show virtual-ip` pod `routing`.

V nasazení s podporou BGP patří `local-as` a `router-id` pod `nodes <uzel> routing bgp`. U `neighbor <ip>` se nastavuje `remote-as`, volitelně `bfd` a `source-ip`. Pro iBGP s BFD je zdrojová adresa povinná. Volba `advertise bgp` patří společné VIP.

[Obsah](#digitalasg-042) · [Rejstřík voleb](#rejstřík-voleb)

## Zapnutí síťového filtru XDP

XDP kontroluje příchozí rámce v jádře před předáním službě. Balíček obsahuje pomocníka `dasg-xdp`. Pro použití filtru potřebujete připojený `bpffs` na `/sys/fs/bpf` už při startu služby, podporu jádra a síťové karty. Příprava služby vytvoří soukromý adresář `dasg`. Zachovejte firewall i aplikační limity.

### Jak změřit provoz bez zahazování paketů

V editoru rozšiřte [příklad HTTPS](#první-web-s-https). `eth0` musí být rozhraní příjmu provozu. Profil určí limit pro celou VIP, `ingress-limits` pro konkrétní port.

```text
set network-protection edge engine xdp
set network-protection edge services automatic
set network-protection edge mode monitor
set network-protection edge syn-per-vip 500
set network-protection edge syn-per-source 30
set ingress-limits web syn-per-second 200
set virtual-ip 192.0.2.10 http listen 443 ingress-limit web
set virtual-ip 192.0.2.10 network-protection edge
set nodes asg01 xdp interfaces [eth0]
set nodes asg01 xdp attach native
show | compare
commit check
```

Po úspěšném `commit check` zadejte `commit`. Teprve při nasazení se brána pokusí připojit filtr. Zadejte `exit` a zkontrolujte [`show xdp` a čítače](#jak-zjistit-proč-xdp-zahazuje-pakety). Volba `generic` je výslovná alternativa k `native`. Před změnou režimu připojení filtr odeberte.

### Kdy začít zahazovat pakety nad limitem

Nejprve změřte běžné špičky a ověřte dostupnost všech povolených služeb. V editoru zadejte `set network-protection edge mode enforce`. [Zkontrolujte a nasaďte změnu](#kontrola-a-nasazení-změn-konfigurace), pak vyzkoušejte spojení od klientů. Pokud filtr zahazuje i potřebný provoz, vraťte nastavení na `monitor` a změnu znovu nasaďte.

> **Zastavení služby nemusí filtr odpojit.** Před odebráním balíčku odstraňte v konzoli vazby XDP včetně předávání a portových limitů. Uložte konfiguraci a ověřte úspěšné nasazení.

[Obsah](#digitalasg-042) · [Rejstřík voleb](#rejstřík-voleb)

## Limity XDP pro adresu, port a zdroj

`network-protection <id>` sdílí hodnoty pro celou VIP. `ingress-limits <id>` nastavuje samostatné rozpočty každého přiřazeného portu. Limity platí na jedné bráně pro všechna její rozhraní dohromady v pevných sekundových oknech.

| Za sekundu | Celá VIP | Jeden port | Na zdroj v daném rozsahu |
| --- | --- | --- | --- |
| TCP SYN | `syn-per-vip` | `syn-per-second` | `syn-per-source` |
| Datagramy UDP | `udp-packets-per-vip` | `udp-packets-per-second` | `udp-packets-per-source` |
| Bajty dat UDP | `udp-bytes-per-vip` | `udp-bytes-per-second` | `udp-bytes-per-source` |

Paketové limity mají rozsah 1 až 10 milionů, bajtové 1 až 10¹². U webu s `http3 true` nastavte také limity UDP. Počítejte s více klienty za jednou IP. Kromě limitu na zdroj nastavte i souhrnnou mez.

### Které adresy a porty filtr XDP kontroluje

- `interfaces` obsahuje 1 až 8 vstupních rozhraní. Na uzlu lze chránit nejvýše 64 IP a 4 096 portů včetně výjimek.
- `deny-sources` odkazuje na [skupinu sítí](#skupiny-sítí-a-portů). Filtr posuzuje nové TCP SYN a datagramy UDP na chráněných portech. Fragmenty a nepodporované hlavičky mohou pokračovat do síťové vrstvy.
- Před `unused-tcp true` na sdílené adrese zahrňte všechny ostatní potřebné porty do `other-ports`. Použijte například `set network-protection edge other-ports management`. Výjimky nesmějí kolidovat s chráněným portem.
- `unused-udp true` vyžaduje na VIP `dedicated-ingress true`. Nepoužívejte ji pro odchozí spojení, odpovědi UDP mohou být zahozeny.

Při `catalog_limited` nebo `reputation_limited` se daná sada nevešla do XDP. Vyhodnocuje ji dál protokolová služba. Během výzvy ACME HTTP-01 ověřte v `show xdp` dočasnou výjimku pro TCP 80 jen na dotčených IP.

[Obsah](#digitalasg-042) · [Rejstřík voleb](#rejstřík-voleb)

## Jak zjistit, proč XDP zahazuje pakety

### Zahazuje brána provoz na HTTPS?

```text
show xdp
show xdp counters
show xdp metrics 192.0.2.10 tcp 443
show xdp drops 192.0.2.10 tcp 443
```

1. V `show xdp` ověřte `available`, rozhraní a `attach`. Porovnejte číslo uložené konfigurace `configured_revision` s revizí filtru `revision`. Při `available: false` chybí snímek. Zkontrolujte `deployment`, případný `deployment_code`, dostupnost `bpffs` a rozhraní.
2. Dva odečty srovnávejte jen při shodné `generation`. `traffic` zahrnuje všechny rámce na připojených rozhraních včetně soukromého spoje. `counters` popisuje rozhodnutí filtru. `passed` zahrnuje jen vyhodnocené průchody chráněným portem.
3. V `monitor` se zaznamená důvod. V `enforce` se při zahození započítá stejný paket také do `dropped`. Obě hodnoty nesčítejte.

### Příklad výřezu z `show xdp metrics`

```json
{
  "truncated": false,
  "metrics": [
    {"vip": "192.0.2.10", "service": "http", "transport": "tcp",
     "port": 443, "reason": "denied_source", "packets": 6, "bytes": 360},
    {"vip": "192.0.2.10", "service": "http", "transport": "tcp",
     "port": 443, "reason": "dropped", "packets": 6, "bytes": 360}
  ]
}
```

V tomto příkladu se zahodilo šest paketů. Prověřte skupinu `deny-sources`. U `source_limit`, `vip_limit` či `service_limit` porovnejte [naměřené hodnoty](#měření-provozu-a-zahozených-paketů-v-xdp) s [limity](#limity-xdp-pro-adresu-port-a-zdroj). Pro HTTP/3 zopakujte dotaz s `udp 443`.

`metrics` a `drops` lze omezit postupně adresou, transportem a portem. Při `truncated: true` se do 128 řádků nevešel celý rozpis už před výběrem. Pro celkové počty použijte `show xdp counters`.

[Obsah](#digitalasg-042) · [Rejstřík voleb](#rejstřík-voleb)

## Měření provozu a zahozených paketů v XDP

Nejdřív v konzoli zadejte `show xdp ?`. Pokud sestavení nenabízí `live`, zaznamenejte dvakrát s odstupem několika sekund [čítače XDP](#jak-zjistit-proč-xdp-zahazuje-pakety). Porovnejte jejich přírůstky při stejné hodnotě `generation`.

Příkaz `show xdp live 10` vypíše deset měření po jedné sekundě. Pokud počet vynecháte, měření ukončíte klávesami Ctrl+C. První rychlosti se objeví po druhém odečtu.

```text
dt(s)       pkt/s       Mbit/s      drop/s  drop-Mbit/s  drop-%     dropped
 1.00      1000.0       8.0000       100.0       0.4000   10.00         650
```

Filtr za sekundu zpracoval 1 000 paketů a 100 z nich zahodil (10 %). Sloupec `dropped` ukazuje 650 zahození od začátku této generace. `dt(s)` je skutečná doba mezi snímky. Při změně generace čítačů začíná měření znovu.

### Jak najít přetížený port a důvod zahození

```text
show xdp live by interface 5
show xdp live by vip interface eth0 5
show xdp live by port vip 192.0.2.10 5
show xdp live by reason vip 192.0.2.10 protocol tcp port 443 5
```

| Seskupení za `by` | Co porovnáte |
| --- | --- |
| `interface`, `vip` | Zatížení jednotlivých rozhraní nebo cílových adres. |
| `protocol`, `port` | Druh provozu a cílové porty. Port 443 najdete zvlášť jako `tcp/443` a `udp/443`. |
| `listener` | Kombinaci rozhraní, IP, protokolu a portu. |
| `reason` | Skutečná zahození podle příčiny. `share-%` vyjadřuje podíl na zahozeních ve výběru. |
| [`source`](#které-zdrojové-adresy-posílají-nejvíc-paketů) | Zdrojové IP podle počtu přijatých nebo zahozených paketů za sekundu. |

Filtry `interface`, `source`, `vip`, `protocol` a `port` lze kombinovat i bez `by`. Počet intervalů patří na konec. Pro protokol lze zadat také `icmp`, `icmpv6`, `non-ip` nebo číslo 0 až 255. Port patří TCP či UDP.

`drops-by-reason` rozepisuje poslední interval, např. `denied_source=3,unused_udp=2`. Při seskupení nebo filtrování počítá `dropped` zahození od začátku podrobného sběru. Ten končí po pěti sekundách bez odběru.

Po filtrování a seřazení uvidíte až 128 aktivních skupin. Při hlášení `Partial XDP data` se zaplnila tabulka 8 192 kombinací a nové kombinace mohou chybět. Úplný součet za uzel ukáže `show xdp live` bez filtrů.

[Obsah](#digitalasg-042) · [Rejstřík voleb](#rejstřík-voleb)

## Které zdrojové adresy posílají nejvíc paketů

Ověřte příkazem `show xdp live by ?`, že vaše sestavení nabízí `source`. Tato volba seskupí provoz podle zdrojové IP. Pořadí určuje poslední interval. Výchozí `sort packets` řadí zdroje sestupně podle `pkt/s` včetně zahozených paketů. Volba `sort drops` zobrazí jen adresy, ze kterých filtr zahodil alespoň jeden paket, sestupně podle `drop/s`. Řazení lze měnit jen u `by source`.

```text
show xdp live by source 1
show xdp live by source sort drops 1
show xdp live by source sort drops vip 192.0.2.10 protocol tcp port 443 5
```

### Jak číst pořadí zdrojů

Tabulka ukazuje vybrané sloupce prvního výpisu za jednu sekundu na modelových datech.

| `source` | `pkt/s` | `drop/s` | `drop-%` | `drops-by-reason` |
| --- | ---: | ---: | ---: | --- |
| `198.51.100.27` | 1000.0 | 10.0 | 1.00 | `source_limit=10` |
| `203.0.113.8` | 200.0 | 50.0 | 25.00 | `source_limit=40,vip_limit=10` |
| `2001:db8::27` | 10.0 | 0.0 | 0.00 | `-` |

Nejvíc paketů přišlo z `198.51.100.27`. Při `sort drops` vede `203.0.113.8`. Filtr zahodil 50 z jejích 200 paketů, takže `drop-%` je 25 %. Adresa `2001:db8::27` z výpisu zmizí. Třetí příkaz porovnává zdroje jen pro TCP port 443 na VIP `192.0.2.10`.

### Rozbor jedné adresy

Filtr `source IP` vybere jednu adresu IPv4 nebo IPv6. Bez `by` získáte součet, s `by reason` příčiny zahození a s `by listener` rozhraní, cílové VIP, protokoly a porty. Zdroj a VIP musí mít stejnou verzi IP.

```text
show xdp live source 203.0.113.8 5
show xdp live by reason source 203.0.113.8 5
show xdp live by listener source 2001:db8::27 5
```

U `203.0.113.8` připadá na `source_limit` 40 z 50 zahození. Ve výpisu `by reason` má tedy tento důvod podíl 80 % (`share-%`). Zkontrolujte [limit na zdroj](#limity-xdp-pro-adresu-port-a-zdroj). Hlášení `No matching drops` znamená, že ve výběru nebylo zaznamenáno žádné zahození.

Přehledy s `by source` nebo `source IP` sdílejí samostatný sběr. XDP čte adresu z hlavičky paketu. Za NAT může jednu IP sdílet více klientů a odesílatel může adresu podvrhnout. Rámce bez rozpoznané IP hlavičky v přehledu zdrojů chybějí.

[Obsah](#digitalasg-042) · [Rejstřík voleb](#rejstřík-voleb)

## Předávání TCP mezi branami

Pokud mají obě brány v [`show cluster`](#stav-clusteru-a-sdílení-dat-mezi-branami) mezi podporovanými funkcemi `tcp-handoff`, může po změně trasy `asg02` předat paket už otevřeného spojení na `asg01`. Původní proces musí dál běžet. Nový TCP SYN zpracuje vstupní brána. Přenos neřeší výpadek původního procesu, UDP ani QUIC.

### Co vyžaduje přímé spojení bran

- Předávání vyžaduje [cluster](#založení-a-rozšíření-clusteru) (`tcp_handoff_requires_cluster`). Sdílenou VIP s ochranou TCP přiřaďte právě této dvojici. Na obou branách nastavte `attach native` a profil `enforce`.
- Vyhraďte přímý ethernetový spoj bez VLAN a dalších účastníků. Karty musí zvládat přesměrování a vysílání XDP. MTU soukromého portu musí stačit největšímu veřejnému vstupu.
- Rámce používají původní IP klienta. Ověřte firewall, kontrolu zpětné cesty (`rp_filter`) a odchod odpovědí veřejnou cestou. **Rámce nemají dodatečné šifrování ani ověření původu.** Spoj držte fyzicky oddělený.

### Jak zapnout předávání TCP na rozhraní eth1

Příklad předpokládá již nasazenou ochranu na obou veřejných vstupech a vyhrazený port `eth1`. Příkazy zadejte v editoru na vedoucím uzlu.

```text
set nodes asg01 xdp handoff-interface eth1
set nodes asg02 xdp handoff-interface eth1
show | compare
commit check
```

Pokud kontrola prošla, uložte konfiguraci příkazem `commit` a zadejte `exit`. Na obou branách zkontrolujte `show cluster` a `show xdp`. Očekávejte `handoff_ready: true` a v `handoff` povolené `sending` i `receiving`.

Předání se týká vhodných TCP paketů s ACK nebo RST bez SYN. Místní spojení má přednost. Fragmenty, IPv4 s volbami a IPv6 s rozšiřujícími hlavičkami se nepředávají. Po dvou sekundách bez čerstvé zprávy agent přestane potvrzovat připravenost. Oprávnění v jádře vyprší do pěti sekund od poslední obnovy.

[Obsah](#digitalasg-042) · [Rejstřík voleb](#rejstřík-voleb)

## Když nefunguje předávání TCP mezi branami

### Proč brána odmítla přejít do údržby?

Na `asg01` hlásí `show cluster` v části `capabilities` ztrátu řídicího spojení.

```json
{
  "handoff_peer": "asg02", "handoff_ready": false,
  "handoff_reason": "peer_disconnected"
}
```

Při `tcp_handoff_not_ready` vedoucí uzel odmítl běžné odstavení. Na obou branách porovnejte `show cluster` a `show xdp`. Ověřte zvlášť řídicí síť a přímý spoj.

| `handoff_reason` | Další krok |
| --- | --- |
| `inactive` | Ověřte členství, roli, revizi a údržbu obou bran. |
| `peer_disconnected` | Chybí čerstvá zpráva od druhé brány. Zkontrolujte řídicí síť a shodu revizí. |
| `not_negotiated` | V `negotiated` chybí `tcp-handoff`. Ověřte podporu i konfiguraci obou stran. |
| `local_xdp_unavailable`, `peer_xdp_unavailable` | Na označené straně ověřte dostupnost XDP, revizi a vyhrazené rozhraní. |
| `mac_conflict` | Soukromé porty musejí mít různé MAC adresy. |
| `waiting_for_local`, `waiting_for_peer` | Některá strana ještě nepotvrdila směr předávání. Zkontrolujte `sending` a `receiving`. |

### Jak ověřit, že druhá brána pakety přijímá

V `show xdp counters` porovnejte přírůstek `handoff.redirected` na odesílající bráně s `handoff.received` na přijímající. První údaj potvrzuje rozhodnutí o přesměrování. Při rozdílu ověřte linku, MTU, `rejected` a `limited`. Počty platí pro celý spoj. `limited` značí vyčerpání limitu 100 000 rámců nebo 125 000 000 bajtů za sekundu v jednom směru.

Po obnově ověřte oba směry a [sdílení přihlášení](#jak-zjistit-příčinu-blokace-přihlášení). Před předáním výpisů odstraňte soukromé údaje. Nepřikládejte zálohu, klíče ani pozvánky.

[Obsah](#digitalasg-042) · [Rejstřík voleb](#rejstřík-voleb)
