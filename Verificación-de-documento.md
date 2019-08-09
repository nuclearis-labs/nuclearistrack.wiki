A la hora de verificar la autenticidad de un documento por el cliente o "MO" se sigue los siguientes pasos:

* Acceder la pagina de verificación de archivo.
* Selección del archivo a verificar.

Una vez enviado el formulario y el archivo, el back-end hace lo siguiente:
* Genera un hash (SHA256) con la funcionalidad de NodeJS [crypto.createHash()](https://nodejs.org/api/crypto.html#crypto_crypto_createhash_algorithm_options)

* Chequea si existe una entrada en el contrato.
  * Si se encuentre una entrada, se avisa que el documento es autentico y se devuelve toda la información guardada en el contrato inteligente:
    * Nombre de archivo
    * SHA256 Hash del archivo
    * Enlace a IPFS Gateway para ver archivo
    * Fecha y hora de subida de archivo
    * De que lugar geográfico fue subido el archivo
  * Sin una entrada:
    * Se avisa que el archivo no fue encontrado y por lo cual no se puede verificar su autenticidad.
