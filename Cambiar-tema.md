**Aquí podemos ver como se cambian los estilos de nuestra aplicación cuando utilizamos la opción del menu "cambiar tema".**

Para la interfaz hemos utilizado un toogle, ya que solo tenemos dos opciones y vimos que era lo más adecuado.
Aquí podemos ver los colores de nuestros dos temas (además de añadirlos en el servicio debemos añadirlos en variables.scss para que puedan ser utilizados):
***

 light:

       { themeVariable: '--ion-color-primary', value: '#222020'},
       { themeVariable: '--ion-item-color', value: '#000'},
       { themeVariable: '--ion-color-text', value: '#000'},
       { themeVariable: '--ion-background-color', value: '#ffffff'},
       { themeVariable: '--ion-card-text', value: '#222020'},
       { themeVariable: '--ion-title-text', value: '#ffffff'}
***


 dark:
      
       { themeVariable: '--ion-color-primary', value: '#ffffff'},
       { themeVariable: '--ion-item-color', value: '#FFF'},
       { themeVariable: '--ion-color-text', value: '#FFF'},
       { themeVariable: '--ion-background-color', value: '#383838'},
       { themeVariable: '--ion-card-text', value: '#a2a4ab'},
       { themeVariable: '--ion-title-text', value: '#f4f5f8cc'}
         

![cambiar tema](https://raw.githubusercontent.com/ajluceno/turismo/master/fotosTurismoApp/cambioTema2.png)