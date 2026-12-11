# UANCI-PH01 · Tricahue

*Captura de credenciales y tarjeta con operador en vivo.* Un operador humano sigue a la víctima en tiempo real y le empuja pantallas ("clave incorrecta", "ingresa tu código") hasta sacarle la tarjeta, las claves de la banca en línea y el segundo factor.

**Cómo capta víctimas** (ha ido rotando):

- **Tiendas falsas de suplementos deportivos** (proteínas, creatina) promocionadas en redes sociales (TikTok, Instagram) con precios de mayorista. El checkout ofrece dos vías: *transferencia* a cuentas de terceros, con un temporizador de "stock reservado" para meter prisa, o *tarjeta*, que lleva a una página de pago falsa con selector de bancos. Activo desde marzo de 2026 y con tiendas activas aún en noviembre.
- **Telcos falsas** (Entel, Movistar, WOM) con renovación de equipo, oferta o deuda, que derivan a un pago falso de Compraquí (BancoEstado), una pasarela de pago o un banco. Desde julio de 2026.

Usa dominios desechables (.online, .shop, .store, .site, y .cl parecidos a marcas de pago) en hosting compartido, y a veces sitios WordPress legítimos comprometidos: bloquea el dominio, nunca la IP.

**Si eres víctima:** una tienda que solo acepta transferencia a una cuenta personal o con cuenta regresiva para pagar es una señal de alerta. Si ingresaste datos de tarjeta o claves, llama de inmediato a tu banco.

**Origen probable:** Chile (operador local), confianza alta. **Zona de operación:** indicios de actividad desde la Región del Biobío (centro-sur), confianza media. Activo al menos desde marzo de 2026 con variantes del mismo esquema.

**Por qué Tricahue:** el loro tricahue es bullicioso y "habla". Este actor conversa con la víctima en tiempo real: un operador humano la guía hasta sacarle la clave y el segundo factor.

**65** sitios · **5** activos · 2026-03-03 → 2026-12-10

Marcas suplantadas: [Banco de Chile](../../marcas/banco-de-chile/), [BancoEstado](../../marcas/bancoestado/), [Entel](../../marcas/entel/), [Movistar](../../marcas/movistar/), [Tiendas falsas (sin marca)](../../marcas/tiendas-falsas/), [Transbank (Webpay)](../../marcas/transbank/), [WOM](../../marcas/wom/)

- Bloquear: [`activos.txt`](activos.txt)
- Histórico: [`iocs.csv`](iocs.csv)

| Detectado | Dominio | Marca | Tipo | Estado |
|---|---|---|---|---|
| 2026-12-10 | `contrata-entel[.]online` | Entel | captura de credenciales y tarjeta | 🔴 activo |
| 2026-12-01 | `checkout-verificacion[.]online` | BancoEstado | captura de credenciales y tarjeta | 🔴 activo |
| 2026-11-27 | `compraraqui[.]shop` | BancoEstado | credenciales bancarias | 🔴 activo |
| 2026-11-19 | `comprameaqui[.]online` | BancoEstado | credenciales bancarias | caido |
| 2026-11-08 | `portal-entel[.]online` | Entel | datos personales y pago | caido |
| 2026-11-05 | `aquicompre[.]store` | BancoEstado | credenciales bancarias | caido |
| 2026-11-04 | `compremeaqui[.]shop` | BancoEstado | credenciales bancarias | caido |
| 2026-10-13 | `suplestoop[.]cl` | Tiendas falsas (sin marca) | tienda falsa (señuelo) | 🔴 activo |
| 2026-10-03 | `mundo-entel[.]online` | Entel | datos personales y pago | caido |
| 2026-09-23 | `compreaqui[.]live` | BancoEstado | credenciales bancarias | caido |
| 2026-09-22 | `webpay-comercio[.]online` | Banco de Chile | credenciales bancarias | caido |
| 2026-09-22 | `recargas-wom[.]online` | WOM | datos personales | 🔴 activo |
| 2026-09-17 | `equipo-entel[.]online` | Entel | datos personales y pago | caido |
| 2026-09-17 | `compreme-aqui[.]online` | BancoEstado | credenciales bancarias | caido |
| 2026-09-08 | `promocion-movistar[.]shop` | Movistar | datos personales y pago | caido |
| 2026-09-07 | `compraqui-web[.]online` | BancoEstado | credenciales bancarias | caido |
| 2026-09-04 | `compre-aqui[.]site` | BancoEstado | credenciales bancarias | caido |
| 2026-09-02 | `compra-qui[.]site` | BancoEstado | credenciales bancarias | caido |
| 2026-08-28 | `comprar-aqui[.]online` | BancoEstado | credenciales bancarias | caido |
| 2026-08-25 | `portate-movistar[.]shop` | Movistar | datos personales y pago | caido |
| 2026-08-25 | `equipo-movistar[.]online` | Movistar | datos personales y pago | caido |
| 2026-08-24 | `tu-movistar[.]shop` | Movistar | datos personales y pago | caido |
| 2026-08-24 | `compraraqui[.]store` | BancoEstado | credenciales bancarias | caido |
| 2026-08-24 | `comprar-aqui[.]shop` | BancoEstado | credenciales bancarias | caido |
| 2026-08-24 | `compra-qui[.]shop` | BancoEstado | credenciales bancarias | caido |
| 2026-08-22 | `tu-comercio[.]online` | BancoEstado | credenciales bancarias | caido |
| 2026-08-22 | `movistarofertchile[.]cl` | Movistar | datos personales y pago | caido |
| 2026-08-22 | `entel-renueva[.]shop` | Entel | datos personales y pago | caido |
| 2026-08-22 | `compremeaqui[.]online` | BancoEstado | credenciales bancarias | caido |
| 2026-08-22 | `compra-qui[.]online` | BancoEstado | credenciales bancarias | caido |
| 2026-08-22 | `comercios-verificacion[.]online` | BancoEstado | credenciales bancarias | caido |
| 2026-08-21 | `equipos-entel[.]store` | Entel | datos personales y pago | caido |
| 2026-08-19 | `renueva-entel[.]online` | Entel | datos personales y pago | caido |
| 2026-08-06 | `movistarofertachile[.]cl` | Movistar | datos personales y pago | caido |
| 2026-08-05 | `tu-portal[.]store` | Transbank (Webpay) | credenciales bancarias | caido |
| 2026-08-05 | `tu-portal[.]shop` | Transbank (Webpay) | credenciales bancarias | caido |
| 2026-08-05 | `tu-metodo[.]shop` | Transbank (Webpay) | credenciales bancarias | caido |
| 2026-08-05 | `renueva-one[.]store` | Movistar | datos personales y pago | caido |
| 2026-08-05 | `renueva-movistar[.]site` | Movistar | datos personales y pago | caido |
| 2026-08-05 | `comercio-online[.]online` | Transbank (Webpay) | credenciales bancarias | caido |
| 2026-08-02 | `movistar-online[.]shop` | Movistar | datos personales y pago | caido |
| 2026-07-30 | `portal-enlinea[.]site` | Transbank (Webpay) | credenciales bancarias | caido |
| 2026-07-17 | `pantheonfitness[.]cl` | Tiendas falsas (sin marca) | tienda falsa (señuelo) | caido |
| 2026-07-01 | `webpagosegurotransbak[.]cl` | Transbank (Webpay) | pago con tarjeta | caido |
| 2026-06-24 | `tu-portal[.]online` | Transbank (Webpay) | credenciales bancarias | caido |
| 2026-06-24 | `casino-webpay[.]cl` | Transbank (Webpay) | pago con tarjeta | caido |
| 2026-06-11 | `comproaqui[.]online` | BancoEstado | credenciales bancarias | caido |
| 2026-06-10 | `imgresawebpay[.]online` | Transbank (Webpay) | credenciales bancarias | caido |
| 2026-06-09 | `pagowebonline[.]cl` | Transbank (Webpay) | credenciales bancarias | caido |
| 2026-06-09 | `carlosb426[.]sg-host[.]com` | Transbank (Webpay) | credenciales bancarias | caido |
| 2026-06-08 | `supleusa[.]cl` | Tiendas falsas (sin marca) | tienda falsa (señuelo) | caido |
| 2026-06-08 | `comcerciowebpay[.]com` | Transbank (Webpay) | credenciales bancarias | caido |
| 2026-06-08 | `carlosb368[.]sg-host[.]com` | Transbank (Webpay) | credenciales bancarias | caido |
| 2026-06-08 | `adnnutrition[.]cl` | Tiendas falsas (sin marca) | tienda falsa (señuelo) | caido |
| 2026-06-05 | `ingreswebpay[.]online` | Transbank (Webpay) | credenciales bancarias | caido |
| 2026-06-04 | `comerciowedpay[.]store` | Transbank (Webpay) | credenciales bancarias | caido |
| 2026-06-02 | `pagowebpay[.]site` | Transbank (Webpay) | credenciales bancarias | caido |
| 2026-06-02 | `olive-bat-844849[.]hostingersite[.]com` | Transbank (Webpay) | credenciales bancarias | caido |
| 2026-06-02 | `ingresawebpay[.]online` | Transbank (Webpay) | credenciales bancarias | caido |
| 2026-05-29 | `usafitness[.]cl` | Tiendas falsas (sin marca) | tienda falsa (señuelo) | caido |
| 2026-05-29 | `pantheonfitt[.]cl` | Tiendas falsas (sin marca) | tienda falsa (señuelo) | caido |
| 2026-04-02 | `movistar[.]digital` | Movistar | datos personales y pago | caido |
| 2026-03-06 | `compraraqui[.]cl` | BancoEstado | credenciales bancarias | caido |
| 2026-03-03 | `ventawebpay[.]com` | Transbank (Webpay) | credenciales bancarias | caido |
| — | `ofertasmovistarchile[.]cl` | Movistar | datos personales y pago | caido |
