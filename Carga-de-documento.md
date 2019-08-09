# Creación de documento

A continuación se detalla el proceso de la carga de un documento por parte de un usuario con el permiso de cargar documentos.

* El usuario accede al panel de control en el cual debe seleccionar _"Subida de documento"_.
* En el formulario que se le presenta debe:
  * Seleccionar el documento a subir.
  * Completar el campo de la identificación de la pieza.
  * Seleccionar el proceso asignado a la pieza.
* Completado el formulario se puede enviar.

Una vez enviado el formulario y el archivo, el back-end hace lo siguiente:
* Genera un hash (SHA256) con la funcionalidad de NodeJS [crypto.createHash()](https://nodejs.org/api/crypto.html#crypto_crypto_createhash_algorithm_options)

* Chequea si existe una entrada en el contrato.
  * Si se encuentre una entrada, se avisa que el documento es un duplicado.
  * Sin una entrada:
    * Se carga el documento a un proveedor de almacenamiento descentralizado como [Pinata](https://pinata.cloud/)
    * Se prepara una transacción con la siguiente información y luego se envía al contrato a ser resguardada:
      * Nombre de archivo
      * SHA256 Hash del archivo
      * Enlace a IPFS Gateway para ver archivo
      * Fecha y hora de subida de archivo
      * De que lugar geográfico fue subido el archivo
