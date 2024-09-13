Una solicitud **POST** es uno de los métodos de solicitud HTTP utilizados para enviar datos a un servidor para ser procesados. 

A diferencia de una solicitud GET, que generalmente recupera información, una solicitud POST envía datos al servidor, como información de formularios, para ser almacenada o procesada. Se suele utilizar en formularios web para enviar datos de usuario, como registros o inicios de sesión. 

Riesgos de usar o no al crear la solicitud POST dentro de axios {withCredentials: true} para que el servidor reconozca de quien viene el post ya que si no reconoce no permitirá hacer la solicitud POST y subir el data. Además de que hay que tener en cuenta que cuando hacemos llamadas a Axios nos devuelve un “promise” hay que decirle al sistema que hacer cuando vuelva “response”, para ello llamamos a <.then>. 
Por ahora, dejamos console log pero después podemos actualizar el componente padre para que rellene la barra lateral de la portfolio manager.
También nos aseguraremos de que podamos si ocurre algún error si ocurren en el componente padre con <.catch>.
```
handleSubmit(event) {
    axios.post(
	“https://mikelgonzalez.devcamp.space/portfolio/portfolio_items”,
	this.buildForm(),
	{withCredentials: true}
    ).then (response => {
	console.log(“response”,  response);
    ).catch (response => {
	console.log(“portfolio from handleSubmit error, error);
    });
event.preventDefault();
}
...
```