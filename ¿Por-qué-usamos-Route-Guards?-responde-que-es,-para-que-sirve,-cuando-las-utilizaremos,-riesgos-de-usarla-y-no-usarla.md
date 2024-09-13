Los **Route Guards** se utilizan en el desarrollo web, sobre todo en aplicaciones de página única, para proteger rutas o caminos específicos y asegurarse de que solo los usuarios autorizados puedan acceder a ellos (por ejemplo, cuando ponemos perfil de usuario, para restringir el acceso solo a usuarios que estén autenticados). Los Route Guards actúan como una barrera, verificando condiciones específicas (como si un usuario está autenticado o tiene ciertos permisos) antes de permitir o denegar el acceso a una ruta.

Podríamos tener el problema de que alguien acceda sin estar loggeado a una ruta (localhost:3000/blog-manager) restringida a autenticados. Esa ruta no debería estar disponible pero aún lo está así que tenemos un serio y gran problema de vulnerabilidad en la seguridad. 

Para poder ocultar la ruta en sí misma y que no haya vulnerabilidad en la seguridad, se oculta la definición de la ruta.

Dentro de documento app.js:

debajo de ComponentDidMount() creamos un nuevo método que devuelva un array por si queremos añadir más rutas, todas las que queramos después pero sólo se enseñarán a loggeados.

Entre las rutas de Contact y Homepage  ponemos un Operador Ternario para que si estamos loggeados nos enseñe la ruta pero si no estamos loggeados, la páginas autorizadas (authorizedPages) no van a mostrarse. 

```
….
authorizedPages() {
	return [Route path = “/blog-manager” = {Blog Manager} />];
}
….
<Route path = “/contact” = component {Contact} />

{ this.state.loggedInStatus === “ ? ( 
	this.authorizedPages() 
) : null }

<Route 
	exact
	path=”/portfolio/:slug”
	component={PortfolioDetail}
/>
...
```
Y si lo probamos localhost:3000, no se podrá encontrar, ni siquiera la ruta que solía salir ya que ya no se renderiza.

Lo interesante es que no hay manera de hackearlo. Desde una perspectiva de seguridad no solo ocultamos el link. Si alguien quisiera acceder a ese link, también estamos ocultando la ruta, así que ni siquiera hay que preocuparse sobre ello y ahora tenemos cogidos los dos lados del espectro: lo que el usuario puede ver y también lo que está en el código base. 