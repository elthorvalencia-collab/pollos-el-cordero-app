# Pollos EL CORDERO — app y página web

Pollos rostizados en calle Lázaro Cárdenas esquina con Reforma, colonia
Tampico Altamira, Tamaulipas. Miércoles a domingo, 11:00 a.m. a 5:00 p.m.
Pedidos para recoger por WhatsApp: 833 340 3606.

- Página web: https://elthorvalencia-collab.github.io/pollos-el-cordero-app/
- App Android gratis: https://github.com/elthorvalencia-collab/pollos-el-cordero-app/releases/download/v1.3/pollos-el-cordero.apk
- App iPhone (Safari → Compartir → Agregar a pantalla de inicio):
  https://elthorvalencia-collab.github.io/pollos-el-cordero-app/app/

Pollo entero $180, medio pollo $100, con dos tipos de salsas, arroz,
cebollitas y tortillas. Solo para recoger. Pagos: efectivo al recoger,
transferencia y depósito (datos bancarios por confirmar, solo el
administrador los captura con su PIN en el panel de dueño).

Los pedidos llegan al negocio por WhatsApp. Precios, menú, teléfono,
horario y datos bancarios se guardan en cada dispositivo (localStorage);
el panel de dueño con PIN los modifica. Sin servidor por el momento.

Cliente fiel: +5 puntos por pedido; al juntar 200 puntos se pregunta en el
local por el premio o cupón. La escala y el nombre del premio/cupón los
modifica solo el administrador con su PIN en el panel de dueño.

Mini juego "Atrapa el pollo": pasatiempo de 30 segundos dentro de la app y
la página (tocar pollitos/tortillas, evitar el chile). Da puntos de cliente
fiel muy poco a poco: 1 punto por cada 25 de puntaje, con tope de +2 puntos
al día por dispositivo; al llegar al tope se puede seguir jugando por
diversión y los puntos vuelven al día siguiente. El tope diario y la meta
de puntaje los modifica solo el administrador con su PIN en el panel.

## Horario de Navidad 2026

Pollos EL CORDERO cierra el **25 de diciembre de 2026** y el **1 de enero de 2027** (confirmado por Héctor). La página y la app muestran el aviso en portada, marcan cerrado esos días y bloquean enviar pedido para recoger en esas fechas. El aviso se oculta solo desde el 2 de enero de 2027; el bloqueo queda en el código sin efecto para fechas pasadas.

## v1.2 — recomendación completa
Apartado con fecha y hora de recogida (mié.–dom. 11–5, bloqueo 25 dic/1 ene),
repetir pedido en 1 toque, estado del pedido (recibido → en rosticero → listo),
"se acabó el pollo" en 1 toque desde el panel del dueño con aviso y bloqueo local,
promoción del día editable por el dueño (por defecto por confirmar), copiar
CLABE solo si el dueño capturó datos, estado de pago/comprobante visible, puntos
con barra de progreso, reseñas destacadas y panel con pedidos de hoy, WhatsApp al
cliente y resumen de ventas semana/mes y pollos vendidos con datos del dispositivo.
Sin servidor: estados y resumen viven en cada dispositivo; WhatsApp confirma.

## v1.3 — registro de administrador cerrado
El registro de administrador quedó cerrado en el código: ningún dispositivo sin PIN ya creado puede crear la primera cuenta ni el primer PIN. El dispositivo del dueño que ya tiene su PIN conserva su acceso y solo puede cambiarlo dentro del panel ya autenticado. Mensaje: “Registro de administrador cerrado. Solo entra el dueño con su PIN ya creado.”
