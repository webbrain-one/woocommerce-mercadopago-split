

# Split de Pago de Mercado Pago (WooCommerce + WCFM) / Split Payment
Hack del plugin de Mercado Pago para WooCommerce 4.6.0 (https://github.com/mercadopago/cart-woocommerce/releases/tag/v4.6.0) para habilitar el split de pago con el plugin de marketplace "WCFM Marketplace – Best Multivendor Marketplace for WooCommerce" (https://wordpress.org/plugins/wc-multivendor-marketplace/)

## ¡Puntos de atención!!!!
El hack fue realizado para cubrir necesidades muy específicas de un proyecto. Al usarlo en otros proyectos es posible que tengas problemas que no voy a resolver :) Prueba y adapta el código como quieras. Si encuentras oportunidades de mejora, ¡avisa! Quizás, si tengo tiempo, pueda organizarlo todo para uso general, pero no esperes por eso...

- este plugin no respeta todas las configuraciones del marketplace, solo calcula la comisión de acuerdo con la comisión global e incluye o no el envío en la comisión del marketplace
- el proceso de crear usuarios de prueba (si lo necesitas) es un parche improvisado en el archivo /woocommerce-mercadopago-split.php

¡PRUEBA MUY BIEN TU MARKETPLACE, CON PRODUCTOS MUY BARATOS (R$ 1,00) PRIMERO, ANTES DE PONERLO EN PRODUCCIÓN Y TENER PROBLEMAS CON EL DINERO DE LOS VENDEDORES!

## Instalación
1. Descarga un archivo .zip de este plugin, aquí en GitHub en el botón verde "Code" -> "Download ZIP";
2. En la administración de WordPress, accede al menú "Plugins" -> "Añadir nuevo";
3. En la página "Instalar plugins", haz clic en el botón "Subir plugin" (en la parte superior, junto al título de la página);
4. Sube el archivo .zip y activa el plugin.

## Configuración
1. En la administración de WordPress, accede al menú "WooCommerce" -> "Configuración";
2. Crea una página para el botón de vincular cuentas y pega el shortcode: [wcmps_integrar_contas];
3. Copia y reserva la URL de esta nueva página para informarla en el paso 7 de la creación de la aplicación.
4. Accede a la pestaña "Pagos", activa y configura el plugin. Será necesario crear la aplicación en Mercado Pago antes de configurar;

## Creación de app en Mercado Pago
Es necesario crear la aplicación en Mercado Pago. Sigue estos pasos:
1. accede a tu cuenta en mercadopago.com.br;
2. en el menú lateral, accede a "Tu negocio" -> "Configuración";
3. desplaza la página hasta el final y accede a "Credenciales";
4. en la barra gris, con una app ya creada, haz clic en los 3 puntos a la derecha y en "Crear nueva aplicación";
5. haz clic en el botón "Crear nueva aplicación";
6. en la primera pantalla, completa la información;
7. en la segunda pantalla, marca MP Connect / Marketplace mode, e informa la "Redirect URL" usando la dirección copiada en el ítem 3 de *Configuración* (tópico anterior). Deja los otros ítems como están y haz clic en "Crear aplicación".

## Consejos
- la configuración del porcentaje de comisión del Marketplace se configura en el plugin WCFM Marketplace. *Atención:* en este hack solo es posible este formato de comisión;
- para modificar el código del plugin, accede al commit "Hack concluído" (https://github.com/alexlana/woocommerce-mercadopago-split/commit/d9c2509de3b2f322809b8f465804711e07493e36). En esta página puedes ver los principales puntos donde el plugin fue modificado para saber por dónde empezar. Pero ten en cuenta que hubo commits posteriores;
