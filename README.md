# Antes de automatizar tu WhatsApp

La guía completa del video, para que la leas con calma o se la pases a tu Claude.

Llevo casi tres años construyendo agentes de inteligencia artificial para WhatsApp. En ese tiempo Meta cambió precios, reglas y formas de conectar más de una vez. Aquí está todo lo que reviso yo antes de conectar un número, con los datos al 12 de diciembre de 2026 y la fuente oficial de cada cosa al final.

> **Si se la pasas a Claude**, dile algo así. *"Lee esta guía. Mi negocio es [rubro], estoy en [país], me escriben unas [cantidad] personas al día y [sí / no] quiero seguir contestando desde mi celular. Dime qué vía me conviene y cuánto me costaría al mes."*

---

## 1. Las dos formas de conectar un agente

| | API oficial de Meta | No oficiales (Evolution API, WAHA, Baileys) |
|---|---|---|
| Cómo se conecta | Tu número se registra en una cuenta de WhatsApp Business dentro de tu portafolio de Meta | Escaneas un código QR, como en WhatsApp Web y el programa queda como un dispositivo vinculado |
| Cuánto le pagas a Meta | Por cada mensaje entregado | Nada por mensaje (algunas no oficiales sí cobran su propio servicio) |
| Si rompes una regla | Aviso, bloqueos de plantillas de 1 a 3 días, luego de 5, 7 o 30 días sin mandar y al final el bloqueo de la cuenta. Puedes apelar como empresa | Bloqueo temporal del número y, si sigues, permanente. Sin días contados, sin códigos de error y sin a quién apelar |

Las condiciones de WhatsApp prohíben la mensajería automática y los envíos masivos, así que una no oficial va contra sus reglas aunque funcione.

**Mi criterio con las no oficiales.** Le sirven a un negocio pequeño que recibe menos de 100 mensajes al día, que solo responde a quien le escribe y que no manda campañas masivas. Es justo lo que pide la ayuda de WhatsApp, que solo le escribas a quien te contactó antes o te pidió que le escribas. El riesgo baja mucho, pero no desaparece. Mi propio número está en Evolution API porque si me lo banean, el que pierde soy yo. Con el número de un cliente no me la juego.

Si vas por Evolution API, mantenlo actualizado. La última versión estable es la 2.3.8, de noviembre de 2026. Arregla las desconexiones y las instancias que se ven conectadas pero no reciben mensajes.

---

## 2. Si conecto el número que ya uso, ¿lo pierdo?

Depende de cómo lo conectes.

**Pasarlo entero a la API.**

- Un número que ya está en WhatsApp no se puede registrar en la API sin borrarlo antes de la aplicación.
- Meta avisa que al borrarlo pierdes tu historial, así que haz una copia antes.
- Después ya no lo usas desde la aplicación del celular, solo desde el sistema.
- Si mandaste mensajes pagados en los últimos 30 días, ese número no se puede borrar de la API.
- Por eso, cuando un cliente va por aquí, le recomiendo un chip nuevo solo para el agente.

**La coexistencia.** El mismo número funciona en la aplicación de WhatsApp Business y en la API a la vez. El agente responde por la API y tú sigues contestando a mano desde el celular.

- Se sincronizan tus contactos y los chats de los últimos 6 meses. Tienes 24 horas desde que conectas para pedir ese historial.
- Lo que contestas tú desde la aplicación sigue siendo gratis. Lo que responde el agente se cobra igual que en la API.
- Lo que pierdes. Los grupos y las llamadas no pasan a la API. Las listas de difusión quedan en solo lectura. Se desvinculan tus dispositivos (luego puedes volver a vincular hasta cuatro). Si el celular pasa unos 14 días sin abrir WhatsApp, la conexión se cae.
- Necesitas WhatsApp Business 2.24.17 o superior. No la activas tú solo, necesitas un socio de Meta, o sea una empresa que Meta autoriza para conectar números de otros. Yo la conecto con YCloud y con Dualhook, que solo conecta el número y no trae pantalla para ver los chats. Va bien si quieres integrarlo a tu propio CRM.
- Tengo un cliente que trabaja así y no ha tenido ningún bloqueo.

**Tech Provider, para conectar tú los números de tus clientes.** Es un permiso que da Meta para conectarlos a tu propia plataforma, así activas la coexistencia sin depender de otro socio. Le sirve al que monta agentes para varios negocios. Esto es lo que te pide.

- Tu negocio verificado en Meta (sección 6).
- Tu aplicación con ícono, categoría y una política de privacidad.
- Videos de tu sistema mandando mensajes y creando plantillas.

Si solo automatizas tu propio WhatsApp, no te hace falta. Yo hoy no lo uso, entro como administrador al portafolio de cada cliente.

---

## 3. Lo que cobra Meta

Desde el 1 de julio de 2025, Meta cobra por mensaje entregado. Lo que tu cliente te escribe no se cobra. Hay cinco tipos de mensaje.

| Tipo | Ejemplo | ¿Es plantilla? |
|---|---|---|
| Marketing | "Esta semana las pinturas están a mitad de precio" | Sí |
| Utilidad | "Tu pedido salió hoy", el recordatorio de una cita | Sí |
| Autenticación | "Tu código es 4821" | Sí |
| Servicio | Tu agente responde el precio de un taladro que le preguntaron | No, es texto libre dentro de las 24 horas |
| Agente de Meta | Lo que responde el agente propio de Meta | Tiene precio aparte (sección 9) |

Una plantilla es un mensaje que Meta te aprueba antes de que lo mandes.

### Las plantillas se pagan aparte

Se pagan desde la primera y no entran en los 1.000 gratis. Precio por mensaje en dólares, según el país de tu cliente.

| País | Marketing | Utilidad y autenticación |
|---|---|---|
| Perú | 0,0703 | 0,0300 |
| Chile | 0,0889 | 0,0200 |
| España | 0,0707 | 0,0200 |
| Argentina | 0,0618 | 0,0260 |
| Brasil | 0,0625 | 0,0068 |
| México | 0,0397 | 0,0085 |
| Colombia | 0,0125 | 0,0008 |
| Resto de Latinoamérica | 0,0740 | 0,0113 |
| Norteamérica | 0,0250 | 0,0034 |

*Resto de Latinoamérica* es Ecuador, Bolivia, Venezuela, Costa Rica, Guatemala, Panamá, Paraguay, Uruguay, República Dominicana, Honduras, El Salvador y Nicaragua.

### Los mensajes de servicio

Hasta septiembre de 2026, responder dentro de las 24 horas era gratis. Desde el 1 de octubre de 2026 ya no.

- Cada número tiene **1.000 mensajes de servicio gratis al mes**. No se acumulan y se reinician cada mes.
- Desde el mensaje 1.001, cada respuesta de tu agente se paga a la tarifa de su país, que es la misma columna de *Utilidad* de la tabla de arriba (Perú 3 centavos, Chile y España 2, México menos de 1, Colombia menos de una décima de centavo).
- Las plantillas de utilidad que mandas dentro de esa ventana también se pagan.
- Si tu cliente te escribe desde un anuncio de Meta, puede salirte gratis hasta 7 días (sección 4).

**Un ejemplo, una ferretería en Perú.** Su agente responde unos 100 mensajes al día, unos 3.000 al mes. Los primeros 1.000 son gratis y los otros 2.000 a 0,03 son unos **60 dólares al mes**. En mensajes de servicio, Perú es el más caro de Latinoamérica.

**Un caso real.** Una empresa de seguros en Perú, cliente mío. Su agente responde entre 3.000 y 15.000 mensajes al mes. En un mes de 10.000, descontando los 1.000 gratis, quedan unos 9.000 por pagar, unos 270 dólares.

**Esos mismos 10.000 mensajes de servicio al mes, descontando los 1.000 gratis, según el país.**

| País | Al mes |
|---|---|
| Perú | unos 270 dólares |
| Argentina | unos 234 |
| Chile y España | unos 180 |
| Resto de Latinoamérica | unos 100 |
| México | unos 76 |
| Brasil | unos 61 |
| Colombia | unos 7 y desde el 1 de enero de 2027 unos 18 |

En Colombia, el 1 de enero de 2027 la tarifa de servicio, utilidad y autenticación se multiplica por dos y medio.

**Dos cosas que no se ven y cuestan.**

- Meta puede cambiar sus tarifas el primer día de cada trimestre. Revisa la tabla en enero, abril, julio y octubre.
- Si no pones un método de pago en tu cuenta, Meta entrega tus 1.000 gratis y después deja de entregar. Desde el 1.001 tu agente ya no responde.

### Lo que pagas además de Meta

- **Un servidor**, la computadora en internet donde vive tu agente las 24 horas. Uno básico cuesta entre 5 y 10 dólares al mes. Si vas por Evolution API, también vive ahí.
- **La inteligencia artificial** que escribe las respuestas, que se paga según lo que lee y lo que escribe. Con un modelo como GPT 6 Luna (0,10 dólares por millón de tokens de entrada y 0,50 de salida en OpenRouter), 10 dólares alcanzan para más de 20.000 respuestas.

**La cuenta completa de la ferretería.** Unos 60 de Meta, 1 o 2 de inteligencia artificial y unos 7 de servidor. **Más o menos 70 dólares al mes.** Con Evolution API te ahorras lo de Meta, pero el servidor y la inteligencia artificial los pagas igual.

---

## 4. Las ventanas de conversación

- Cuando tu cliente te escribe o te llama, se abre una **ventana de 24 horas**. Cada mensaje nuevo suyo la vuelve a abrir.
- Dentro de la ventana, tu agente responde lo que quiera. Fuera de ella, solo puedes mandar plantillas aprobadas y solo a quien te dio su permiso. Un texto normal fuera de la ventana devuelve un error.

**La ventana larga y gratis de los anuncios.** Si tu cliente te escribe desde un anuncio de Meta que abre WhatsApp, tienes **hasta 7 días sin pagar** (antes eran 72 horas). Tiene tres condiciones.

1. Tu cliente te escribe desde el celular, con Android o iPhone. Desde la computadora no cuenta.
2. Le respondes dentro de las primeras 24 horas.
3. Los 7 días cuentan desde tu respuesta.

Dentro de esos días no pagas ni el servicio ni las plantillas de marketing, utilidad o autenticación. Lo único que se cobra igual es el agente de Meta. Solo vale con los anuncios de Meta. Si te escriben desde un anuncio de TikTok, ese mensaje lo pagas.

---

## 5. Listas de difusión y envíos masivos

**En la aplicación** puedes tener todas las listas que quieras, de hasta 256 contactos cada una, pero el mensaje solo le llega a quien tiene tu número guardado. En algunos países WhatsApp ya pone un límite mensual de difusiones y en otros las difusiones comerciales ya se pagan por cada persona que las recibe.

**En la API oficial** no existen las listas de difusión. Mandas una plantilla a cada persona que te dio su permiso y cada una se paga. La de marketing es la más cara. Mandarle una promoción a 1.000 personas en Perú cuesta unos 70 dólares. Meta además pone un tope de mensajes de marketing por persona que no publica y si lo pasas devuelve un error. La ventaja es que la persona no necesita tenerte agendado.

**Desde abril de 2027** las cuentas nuevas solo podrán mandar marketing por otra API de Meta, la de marketing y desde octubre de 2027 será obligatoria para todas.

**Con una no oficial**, para mí es la forma más rápida de perder tu número. Si le mandas la misma promoción a cientos de personas que no te tienen guardado, te pueden bloquear por los reportes o porque el sistema de Meta lo detecta solo.

Para un envío masivo bien hecho necesitas tres cosas. El permiso de cada persona, una plantilla de marketing aprobada y un límite de envío que te alcance.

---

## 6. Los límites

Lo de *"la API solo deja mandar 250 mensajes al día"* se entiende mal. El límite cuenta a cuántas personas distintas les escribes tú primero, fuera de la ventana, en 24 horas. Lo que tu agente responde dentro de la ventana no cuenta. Un agente que solo contesta no tiene límite.

- **Escalones.** 250, 2.000, 10.000, 100.000 e ilimitado.
- **De 250 a 2.000**, tres caminos. Verificar tu negocio en Meta, que te verifique tu socio de Meta, o mandar 2.000 mensajes fuera de la ventana a personas distintas en 30 días, con plantillas de alta calidad. El primero conviene hacerlo desde el inicio.
- **Desde 2.000**, sube solo si tus mensajes son de alta calidad y usas al menos la mitad de tu límite en 7 días. La subida tarda unas 6 horas.
- **Desde el 7 de octubre de 2025**, el límite se comparte entre todos los números de tu portafolio. Un número nuevo hereda el que ya tienes.
- Un portafolio nuevo solo registra 2 números. Sube a 20 cuando verificas tu negocio o llegas al límite de 2.000.
- **La calidad** sigue en verde, amarillo o rojo. Desde octubre de 2025, llegar a rojo ya no te baja el límite, pero te frena la subida. Y si te reportan mucho, Meta te puede castigar igual.

**Verificar tu negocio** es que Meta confirme que tu empresa está registrada. Se hace desde Meta Business Suite, en el Centro de seguridad.

- Te pide el nombre legal, la dirección, el teléfono y una web con conexión segura (https).
- Todo tiene que coincidir tal cual con el registro legal de tu empresa.
- Si Meta no encuentra tu empresa, te pide subir documentos oficiales.
- Puede tardar hasta 14 días laborables en responder.
- Sin verificar, tu agente igual responde. Hace falta para subir el límite por esta vía, para los grupos de la API y para el agente de Meta en la API.

Un cliente tenía una base de contactos desde 2020. Mandarles plantillas a todos de golpe era pedir que lo reportaran, así que lo hicimos por lotes, unos 180 a 200 al día.

---

## 7. Grupos y llamadas

**Grupos con una no oficial.** Puedes leer y responder en el grupo, crearlo, agregar o sacar gente y mencionar a todos. En mi academia tengo un bot por Evolution API que transcribe los audios y devuelve las fotos en un Word. WhatsApp pide permiso antes de agregar a alguien y prohíbe crear grupos de forma automática.

**Grupos con la API oficial** (desde octubre de 2025).

- Máximo 8 personas por grupo.
- Solo entran con un enlace de invitación, tú no los agregas.
- Tu número tiene que ser una cuenta oficial de empresa, que aprueba Meta con el negocio verificado y al menos 30 días en la API. No es lo mismo que pagar Meta Verified en la aplicación.
- Cada mensaje cuenta una vez por cada persona que lo recibe. Un mensaje a un grupo de 5 son 5 mensajes.
- Con coexistencia, tus grupos siguen en el celular, pero el agente no los ve.

Si tu negocio vive de grupos grandes, hoy la API oficial no te sirve para eso.

**Llamadas** (desde julio de 2025). La API oficial ya recibe y hace llamadas, pero solo si tu límite llegó a 2.000. Las que te hace tu cliente son gratis y las que haces tú se cobran por minuto. En casi todos los países tu cliente te tiene que dar permiso antes; en Colombia y México no hace falta, salvo que te lo haya negado. Con coexistencia, las llamadas siguen en el celular.

---

## 8. Los tres MCP oficiales de Meta

Un MCP es un conector para que un agente de inteligencia artificial como Claude maneje una herramienta por ti. Meta tiene tres.

1. **Anuncios**, para tus campañas.
2. **Desarrolladores** (Meta Social Technologies), que crea la app y hasta el portafolio de tu negocio.
3. **WhatsApp** (WhatsApp Business Tools, septiembre de 2026). Agrega tu número a la API, pide que te llegue el código, lo verifica, lo registra, crea plantillas y le dice a Meta a dónde mandar los mensajes que te llegan.

**Lo que sigue siendo tuyo.** Tu agente tiene que estar funcionando antes. Necesitas una cuenta de desarrollador de Meta. Tú recibes el código, subes los papeles para verificar tu negocio y pones la tarjeta.

**Lo que hay que saber.**

- Está en beta y no a todas las cuentas les aparece. Meta dice que es para desarrollar y probar, no para mandar en volumen.
- Solo sirve con números que todavía no están en la API. No sirve para la coexistencia ni para pasar un número desde otra cuenta.
- Puede gastar tu dinero. Cada mensaje que manda se cobra y puede armar una campaña con presupuesto que empieza a correr sola. Claude te pide confirmar antes, así que lee bien qué aceptas.

---

## 9. Cuatro cosas que te cuestan dinero si no las sabes

1. **La moneda.** Al crear tu cuenta eliges en qué moneda te facturan y no se puede cambiar. Meta tiene 16, entre ellas dólares, soles, pesos mexicanos, pesos colombianos y reales.
2. **Cada mensaje se cobra.** Tres mensajes seguidos de tu agente son tres cobros, cuando bastaba uno. Si el agente de la ferretería contesta cada pregunta en tres mensajes, ya no son 3.000 al mes sino 9.000 y la cuenta de Meta pasa de 60 a unos 240 dólares.
3. **El agente de Meta.** Hay dos versiones con el mismo nombre.

   *En la aplicación.* Aprende de tu perfil, tu web, tu catálogo y tus chats. Es gratis hasta un número de respuestas que Meta no publica. Para más está Meta One, desde unos 15 dólares al mes según el país, aunque pagarla no asegura tener el agente. Meta usa esos chats para mejorar su inteligencia artificial. Aunque lo silencies, solo deja de hacerlo si lo borras.

   *En la API.* Aprende de la información de tu negocio, tus preguntas frecuentes, tu web y tu catálogo. Puede agendar si lo conectas a tu sistema de citas. No eliges el modelo ni cuándo le pasa el chat a una persona. Si ya tienes otro agente activo en ese número, no te deja encenderlo. No lo pueden usar negocios de salud, finanzas, gobierno, alcohol, apuestas o farmacias, así que una clínica no puede por esa vía. Por ahora solo está en algunos países; para saber si lo tienes, búscalo en *Herramientas* dentro de la aplicación. Para usarlo desde la API, tu negocio tiene que estar verificado.

   *El precio en la API.* 2 dólares por millón de tokens. Según Meta, un mensaje gasta entre 20.000 y 25.000 tokens, o sea 4 a 5 centavos por mensaje, entre 135 y 150 dólares con los 3.000 mensajes de la ferretería. No tiene los 1.000 gratis y se cobra incluso dentro de la ventana de los anuncios. Sale mucho más caro que un agente propio en cualquier país de Latinoamérica, incluso sumando el mensaje de servicio y la inteligencia artificial. Meta te lo deja probar gratis en algunos números. Para probar está bien, pero si quieres controlar lo que dice y cuánto te cuesta, yo sigo prefiriendo un agente propio.
4. **Estados Unidos.** WhatsApp hoy no entrega plantillas de marketing a números de Estados Unidos.

---

## 10. Lo que haría yo según tu negocio

| Tu caso | Lo que te recomiendo |
|---|---|
| Recién empiezas, menos de 100 mensajes al día y solo respondes a quien te escribe | Evolution API o WAHA, sabiendo que tu número está en juego |
| Tu negocio vive de grupos | Una no oficial, hoy es la única forma de automatizarlos |
| Ya vendes por WhatsApp y no quieres soltar tu celular | API oficial con coexistencia. Tú sigues contestando gratis desde la aplicación y el agente atiende lo demás |
| Te escriben cientos de personas al día o tienes varias sedes | API oficial sin coexistencia, con un número por sede si es posible |
| Solo necesitas respuestas simples y no eres de salud ni de finanzas | Prueba primero el agente de Meta. Lo enciendes desde la aplicación y es gratis hasta cierto número de respuestas. Todavía no llega a todos los países, así que mira si te aparece en *Herramientas*. Si no, ve por las otras opciones |

**Y en cualquier caso con la API oficial, antes de conectar nada**, haz tres cosas.

1. Pon tu tarjeta en la cuenta.
2. Elige bien la moneda.
3. Haz la cuenta con la tarifa de tu país, contando cada mensaje.

Para un negocio como la ferretería, que ya vende todos los días por WhatsApp, 70 dólares al mes es barato frente a perder su número.

---

## Fuentes

Todo lo de arriba está comprobado contra estas páginas el 12 de diciembre de 2026. Meta cambia rápido, así que si lees esto meses después, vuelve a mirarlas.

**Precios y ventanas**

- [Precios de la plataforma de WhatsApp Business](https://developers.facebook.com/documentation/business-messaging/whatsapp/pricing)
- [Precios del agente de Meta y proveedores de inteligencia artificial](https://developers.facebook.com/documentation/business-messaging/whatsapp/pricing/ai-providers)

**Reglas, castigos y límites**

- [Condiciones de servicio de WhatsApp](https://www.whatsapp.com/legal/terms-of-service)
- [Aplicación de políticas](https://developers.facebook.com/documentation/business-messaging/whatsapp/policy-enforcement)
- [Límites de mensajes](https://developers.facebook.com/documentation/business-messaging/whatsapp/messaging-limits)
- [Cambios en los límites de mensajes](https://developers.facebook.com/documentation/business-messaging/whatsapp/upcoming-messaging-limits-changes/)
- [Códigos de error](https://developers.facebook.com/documentation/business-messaging/whatsapp/support/error-codes)
- [Permiso para escribirle a alguien](https://developers.facebook.com/documentation/business-messaging/whatsapp/getting-opt-in)
- [Números de teléfono](https://developers.facebook.com/documentation/business-messaging/whatsapp/business-phone-numbers/phone-numbers)

**Coexistencia, Tech Provider y verificación**

- [Verificar tu negocio en Meta](https://www.facebook.com/business/help/2058515294227817)
- [Tech Provider](https://developers.facebook.com/documentation/business-messaging/whatsapp/solution-providers/get-started-for-tech-providers)
- [Conectar usuarios de la aplicación de WhatsApp Business](https://developers.facebook.com/documentation/business-messaging/whatsapp/embedded-signup/onboarding-business-app-users/)

**Grupos y llamadas**

- [Grupos en la API](https://developers.facebook.com/documentation/business-messaging/whatsapp/groups/)
- [Precios de grupos](https://developers.facebook.com/documentation/business-messaging/whatsapp/groups/pricing)
- [Llamadas](https://developers.facebook.com/documentation/business-messaging/whatsapp/calling)
- [Precios de llamadas](https://developers.facebook.com/documentation/business-messaging/whatsapp/calling/pricing)
- [Permiso para llamar](https://developers.facebook.com/documentation/business-messaging/whatsapp/calling/user-call-permissions)

**Agente de Meta**

- [Meta Business Agent](https://developers.facebook.com/documentation/meta-business-agent/overview)
- [Requisitos](https://developers.facebook.com/documentation/meta-business-agent/requirements)
- [Meta One](https://about.fb.com/news/2026/09/introducing-meta-one-subscription-service/)

**MCP de Meta**

- [Los MCP de Meta](https://developers.facebook.com/documentation/mcp/)
- [MCP de desarrolladores](https://developers.facebook.com/documentation/mcp/devtools-mcp)
- [MCP de WhatsApp Business Tools](https://developers.facebook.com/documentation/mcp/whatsapp-business-tools-mcp)
- [Anuncio del MCP de WhatsApp](https://developers.facebook.com/blog/post/2026/09/15/whatsapp-business-messaging-mcp-ai-agent/)

**No oficiales**

- [Evolution API](https://github.com/EvolutionAPI/evolution-api)
- [WAHA, cómo evitar bloqueos](https://waha.devlike.pro/docs/overview/how-to-avoid-blocking/)
- [Baileys](https://baileys.wiki/)

---

Hecho por Andy Cruz. Si quieres que te acompañe uno a uno, tengo una formación en [dytiacademy.com](https://dytiacademy.com). Si prefieres que lo construya yo para tu negocio, escríbeme en [andycruzh.com](https://andycruzh.com).
