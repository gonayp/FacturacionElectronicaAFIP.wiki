Esta aplicación esta desarrollada en c# y nos permite conectar a los Web Service de AFIP para hacer facturación electrónica.

Se puede hacer facturación electrónica en los servidores de homologación de AFIP o en los de producción.

El sistema lee todos los parámetros necesarios del archivo de configuración, ver el archivo leeme para mas información.

Lo que hace el sistema es pedir autorización al  WSAA, y después se alimenta continuamente de los datos de los comprobantes que encuentra en una base de datos, cuando encuentra un nuevo comprobante manda los datos al WSFE.
