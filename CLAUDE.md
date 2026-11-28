# Werkwijze

Schrijf met de eigenaar in het Nederlands; code, README, CHANGELOG, commits en PR's in het Engels, neutraal.

De regels van het project staan in de kernrepo `simplify`: `docs/regels.md` (werkregels WR en productregels P),
`docs/besluiten.md` en `docs/prompts/startbrieven.md` (brief "Website"). Lees daarvan de principes, alle WR-regels en
P-27, P-30, P-31 en P-36. Simplify 1.5.5 is de basis, niet 0.7.0 (V37). Wat hieronder staat, gaat voor deze repo voor.

## Deze repo: website-plugin (`PelicanSimplify-web`, plugin-id `server-directory`)

- Dit is alleen de plugin voor de eigen Deckzwabbers-website van de eigenaar (deckzwabbers.nl), geen Simplify-add-on
  en niet voor andere Simplify-gebruikers. Hij staat niet op de Hub en werkt bij via `update.json` op `main` (zie
  README, "Release"). Hub-regels, 32 talen en algemene instellingen voor anderen gelden hier dus niet. Een release
  komt er pas na het ja van de eigenaar via de regisseur; uitrollen op het paneel en de website doet de eigenaar.
- Wat hij doet: per server kiest een admin wat de website toont (zichtbaar, beschrijving, modpack, screenshots,
  join-adres). De website haalt de lijst op met een token (`directory:token`); interne adressen (`targetHost`) gaan
  alleen naar de relay van de website, nooit naar bezoekers.
- Join-adres, in deze volgorde: eigen adres > werkend Simplify-subdomein > game-adres > (alleen in testmodus) de
  allocatie. Privé-, Tailscale- en loopbackadressen komen nooit op de website (`tests/public-address.php`).
- De kern is optioneel. Alleen publieke kernmethodes gebruiken (`Simplify\Core\Subdomains\Subdomains`, zie `ADDONS.md`
  van de kern), altijd achter `class_exists`/`method_exists`; zonder kern valt hij terug op het IP-adres en de poort.
- Wat Simplify zelf al doet (bijv. de schakelaar "op de website"), neemt hij over van de kern in plaats van het
  dubbel te bewaren. Zijn admin-pagina staat met de kern onder "Other plugins" en volgt het Simplify-design (§4).
- Lokale checks hier: `bash tests/run.sh` (PHP-syntaxis, alle `tests/*.php`, package-layout). Er is nog geen pint,
  panel-smoke, `hub-check.py` of vertaling in deze repo; zeg dat eerlijk bij "klaar".
- Doorklikken: admin › Server directory, een server bewerken en opslaan; daarna de JSON-feed met token bekijken,
  met én zonder Simplify-kern (met kern: een server met werkend subdomein toont dat adres).
