# Blog-tecnico

# Proyecto Final Mentalidad de Crecimiento y Comunicacion en Entornos Digitales

Autor: Emiliano Schmidt
# Mejorando la Recuperación de Carritos Abandonados en Opal Bags: Un Post-Mortem Constructivo y la Importancia de la Comunicación en Entornos Digitales
Introducción-

En el comercio electrónico, cada carrito abandonado representa una oportunidad de venta perdida. Durante el desarrollo de la estrategia digital para Opal Bags se detectó que una gran cantidad de usuarios agregaban productos al carrito pero no finalizaban la compra.
Este blog técnico documenta el análisis realizado, las acciones implementadas, los aprendizajes obtenidos y cómo la mentalidad de crecimiento permitió transformar un problema comercial en una oportunidad de mejora continua.


Contexto


Opal Bags es una marca argentina dedicada a la venta online de mochilas, bolsos y accesorios urbanos de diseño minimalista.
Como parte de la estrategia de marketing digital, se lanzaron campañas de Meta Ads con el objetivo de atraer tráfico calificado al sitio web y aumentar las ventas del e-commerce.
Si bien las campañas lograban generar un buen volumen de visitas, durante el análisis del comportamiento de los usuarios se observó que una cantidad significativa de ellos agregaba productos al carrito, pero no avanzaba hacia la finalización de la compra. Esta situación era especialmente evidente en las sesiones provenientes de Meta Ads, donde la tasa de conversión resultaba inferior a la esperada.
Ante este escenario, el equipo decidió realizar un análisis post-mortem constructivo para identificar las causas del problema, documentar los hallazgos e implementar mejoras orientadas a optimizar la experiencia de compra.


Problema


Durante el análisis se identificaron tres grupos principales de causas que explicaban el abandono del carrito:

1. Fricción durante el proceso de compra
El checkout requería varios pasos para completar la compra.
Los costos de envío no eran suficientemente claros antes de llegar al pago, generando incertidumbre en los usuarios.

2. Falta de recuperación de usuarios
No existía una estrategia automatizada de email marketing para recordar a los clientes que habían abandonado el carrito ni incentivar el regreso al sitio.

3. Limitaciones en la medición
No se contaba con un seguimiento específico de los usuarios que abandonan el proceso de compra, lo que dificultaba identificar en qué etapa ocurría la mayor pérdida y qué acciones podrían optimizarse.
Como consecuencia, disminuye la tasa de conversión del e-commerce, aumentaba el costo por adquisición de clientes y parte de la inversión realizada en publicidad no lograba traducirse en ventas.

Acciones implementadas (Post-Mortem Constructivo)-


Tras analizar el incidente, el equipo realizó una reunión de post-mortem con el objetivo de identificar las causas raíz del problema sin buscar responsables. A partir de ese análisis, se implementaron las siguientes acciones:
1. Análisis de datos
Se revisó el recorrido completo del usuario mediante Google Analytics 4 para identificar en qué etapa del embudo de conversión se producía el mayor abandono. El análisis mostró que la mayor pérdida de usuarios ocurría entre el carrito y el inicio del checkout, especialmente en las sesiones provenientes de Meta Ads. Esta información permitió priorizar las mejoras sobre el proceso de compra.

2. Simplificación del checkout
Se rediseñó el flujo de compra para reducir la cantidad de pasos necesarios hasta la confirmación del pedido. Además, se incorporó información más visible sobre los costos de envío antes de iniciar el checkout y se reorganizó el formulario para hacerlo más simple e intuitivo, reduciendo la fricción durante la compra.

3. Automatización del email marketing
Se implementó una secuencia automatizada de recuperación de carritos abandonados, enviando un primer correo pocas horas después del abandono y un segundo recordatorio dentro de las siguientes 24 horas. El objetivo fue recuperar usuarios que habían agregado productos al carrito, pero no habían completado la compra, incentivando su regreso mediante recordatorios y beneficios exclusivos.

4. Mejora de la comunicación
Se reforzó la comunicación dentro del sitio web incorporando información más clara sobre medios de pago, cuotas disponibles, tiempos de envío, cambios y devoluciones. De esta manera, se buscó reducir la incertidumbre del usuario antes de finalizar la compra y generar mayor confianza durante el proceso.

5. Documentación y seguimiento
Las conclusiones obtenidas durante el post-mortem fueron documentadas para futuras revisiones y se definieron indicadores de seguimiento que permitieran evaluar el impacto de las mejoras implementadas. Esto facilitó la toma de decisiones basada en datos y promovió una cultura de mejora continua.


Aprendizajes


El análisis permitió extraer varios aprendizajes que servirán como base para futuras optimizaciones:
Las decisiones de marketing deben sustentarse en datos y no únicamente en suposiciones.
Una experiencia de compra simple y transparente impacta directamente en la tasa de conversión.
Documentar los incidentes y realizar post-mortems constructivos facilita la mejora continua de los procesos.
Una comunicación clara reduce la incertidumbre del usuario y mejora la experiencia de compra.
La mejora continua requiere medir de forma permanente indicadores como el recorrido del embudo de conversión (carrito → checkout → compra), la tasa de conversión y el costo por adquisición (CPA), utilizando esos datos para optimizar la estrategia digital.


Evidencia del control de versiones


Durante el desarrollo del proyecto se utilizó GitHub para registrar la evolución del blog técnico.
Los commits permitieron documentar cada mejora realizada.


Commits Relevantes Commit 1: Creación de la estructura inicial del blog; Commit 2: Incorporación del análisis del problema y contexto; Commit 3: Desarrollo del post-mortem constructivo; Commit 4: Incorporación de aprendizajes y reflexión sobre feedback; Commit 5: Versión final publicada mediante GitHub Pages.


Reflexión sobre el Feedback Radicalmente Sincero


Durante la revisión del proyecto apareció una devolución directa: “el problema no es el tráfico; es que el checkout fricciona demasiado y perdemos usuarios antes de iniciar el pago”. Al recibirla, evitamos tomarlo como una crítica personal y lo usamos como disparador para volver a analizar el embudo con datos.
Así confirmamos que la mayor pérdida ocurría entre el carrito y el inicio del checkout (especialmente en sesiones provenientes de Meta Ads). Con ese foco, priorizamos mejoras concretas en el flujo de compra y en la comunicación: simplificamos el checkout, hicimos más visibles los costos de envío y automatizamos la recuperación de carritos abandonados.
Aplicar feedback radicalmente sincero permitió mejorar la documentación del proceso y reforzar una cultura de mejora continua basada en evidencia.


Conclusión


La resolución de este desafío permitió comprobar que los problemas no deben interpretarse como fracasos, sino como oportunidades para mejorar procesos y fortalecer la estrategia digital.
El uso de un análisis post-mortem, la documentación mediante control de versiones y la aplicación de feedback radicalmente sincero contribuyeron a desarrollar una solución más eficiente para Opal Bags.
Esta experiencia demuestra que una mentalidad de crecimiento, acompañada por una comunicación clara y basada en datos, constituye una ventaja competitiva para cualquier proyecto digital.
