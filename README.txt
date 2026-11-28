PROTOTIPO BELCORP — ASISTENTE CONVERSACIONAL DE PEDIDOS

Contenido
- index.html: estructura de la aplicación (SPA de una sola página).
- styles.css: estilos responsive y componentes visuales.
- app.js: navegación e interacciones simuladas.

Cómo abrir
1. Descomprime la carpeta.
2. Abre index.html con Chrome, Edge o Firefox.
3. No requiere instalación, backend, base de datos ni servidor local.

Cómo demostrar
- Dashboard: resumen de consultora, campaña, ventas y KPI.
- Nuevo pedido: elige texto, audio o fotografía.
- Texto: pulsa “Procesar con IA” y luego abre el carrito.
- Audio: pulsa “Transcribir con IA”; el ejemplo representa una referencia ambigua.
- Imagen: carga una imagen y pulsa “Analizar fotografía”. La lectura OCR se simula.
- Carrito: pulsa “Validar pedido”; luego aparecerá “Confirmar Pedido”.
- Excepciones IA: selecciona una alternativa para reemplazar el SKU sin stock.
- Analítica y Arquitectura: vistas ejecutivas y diagrama funcional.

Publicar en GitHub Pages
1. Inicia sesión en https://github.com y crea un repositorio público, por ejemplo belcorp-prototipo.
2. Sube index.html, styles.css, app.js y README.txt a la raíz del repositorio.
3. Abre Settings > Pages.
4. En Build and deployment, elige Deploy from a branch.
5. Selecciona la rama main y la carpeta /(root), y pulsa Save.
6. Espera la publicación. La URL tendrá esta forma:
   https://TU-USUARIO.github.io/belcorp-prototipo/

Publicar en Netlify
1. Entra en https://app.netlify.com/drop.
2. Arrastra la carpeta belcorp-prototipo descomprimida a la zona indicada.
3. Netlify publicará el sitio y mostrará una URL pública *.netlify.app.

IMPORTANTE — ALCANCE ACADÉMICO
Este es un prototipo frontend demostrativo. Los datos de productos, precios, stock, crédito, pedidos, KPI y ROI son ficticios o referenciales. La IA, OCR, transcripción, validación, WhatsApp, Yalo, Amazon Bedrock, Amazon Textract, API Gateway, SomosBelcorp, SAP y BI se representan mediante simulaciones en el navegador. No hay conexión con infraestructura real de Belcorp y no se envían pedidos reales.

La arquitectura se alinea con la propuesta académica del informe: Yalo como plataforma SaaS conversacional, integrada mediante APIs y servicios multimodales de AWS con el entorno SomosBelcorp/SAP. El informe plantea un piloto de 500 consultoras durante 20 semanas y exige confirmación explícita del 100% de los pedidos antes del registro definitivo.
