Welcome to the db2025 wiki!

DB admin
URL: http://190.97.171.13/phpmyadmin

App
URL: http://190.97.171.13/nombre_de_pila

dump DB
[DB Raw](https://github.com/pumanzor/db2025/blob/main/trabajo_final/dreamhome_raw.sql)

Archivo dataset:
[dataset](https://github.com/pumanzor/db2025/blob/main/trabajo_final/reset_and_populate_dreamhome.sql)

<!DOCTYPE html>
<html>
<head>
	
	
</head>
<body lang="es-CL" link="#000080" vlink="#800000" dir="ltr"><p><strong><font face="Quicksand">Objetivo
General:</font></strong></p>
<p><font face="Quicksand"><br/>
Transformar el esquema de base de
datos entregado en el archivo </font><code><font face="Quicksand">dreamhome_raw.sql</font></code><font face="Quicksand">
en un sistema completo, consistente e integrado, capaz de cumplir con
los principios ACID y con operaciones CRUD completas, con
restricciones y seguridad adecuadas.</font></p>
<p><br/>
<br/>

</p>
<p><strong><font face="Quicksand">Archivos proporcionados:</font></strong></p>
<ul>
	<li><p><code><font face="Quicksand">dreamhome_raw.sql</font></code><font face="Quicksand">:
	Estructura inicial sin restricciones.</font></p>
	<li><p><font face="Quicksand">Scripts PHP con funciones de agregar,
	listar, editar, eliminar y visualizar visitas.</font></p>
</ul>
<p><br/>
<br/>

</p>
<p><strong><font face="Quicksand">Instrucciones:</font></strong></p>
<ol>
	<li><p><strong><font face="Quicksand">Analizar la estructura de la
	base de datos</font></strong><font face="Quicksand"> del archivo
	</font><code><font face="Quicksand">dreamhome_raw.sql</font></code><font face="Quicksand">.</font></p>
	<li><p><strong><font face="Quicksand">Modificar el esquema</font></strong><font face="Quicksand">
	para que cumpla con:</font></p>
	<ul>
		<li><p><font face="Quicksand">Reglas de integridad referencial.</font></p>
		<li><p><font face="Quicksand">Restricciones adecuadas en los campos
		(ver recomendaciones).</font></p>
	</ul>
	<li><p><a name="file-name-id-wide"></a><strong><font face="Quicksand">Agregar
	datos de prueba</font></strong><font face="Quicksand"> , </font><font face="Quicksand">se
	debe importar el archivondataset reset_and_populate_dreamhome.sql</font><font face="Quicksand">.</font></p>
	<li><p><strong><font face="Quicksand">Validar funcionamiento de los
	scripts PHP</font></strong><font face="Quicksand"> entregados
	(insertar, actualizar, eliminar, visualizar).</font></p>
	<li><p><strong><font face="Quicksand">Garantizar que el sistema
	completo</font></strong><font face="Quicksand"> cumpla con los
	principios ACID.</font></p>
</ol>
<p><br/>
<br/>

</p>
<p><strong><font face="Quicksand">Recomendaciones para mejorar la
base de datos:</font></strong></p>
<ul>
	<li><p><strong><font face="Quicksand">Restricciones de integridad:</font></strong></p>
	<ul>
		<li><p><font face="Quicksand">Usar </font><code><font face="Quicksand">NOT
		NULL</font></code><font face="Quicksand"> en claves primarias y
		campos requeridos.</font></p>
		<li><p><font face="Quicksand">Agregar </font><code><font face="Quicksand">CHECK</font></code><font face="Quicksand">
		a columnas como </font><code><font face="Quicksand">maxRent</font></code><font face="Quicksand">,
		</font><code><font face="Quicksand">telNo</font></code><font face="Quicksand">,
		</font>
		</p>
		<li><p><font face="Quicksand">Prevenir duplicados con </font><code><font face="Quicksand">UNIQUE</font></code><font face="Quicksand">
		donde corresponda (por ejemplo, </font><code><font face="Quicksand">email</font></code><font face="Quicksand">).</font></p>
	</ul>
	<li><p><strong><font face="Quicksand">Claves foráneas:</font></strong></p>
	<ul>
		<li><p><font face="Quicksand">Asegurar </font><code><font face="Quicksand">FOREIGN
		KEY</font></code><font face="Quicksand"> en todas las relaciones
		entre tablas (por ejemplo, entre </font><code><font face="Quicksand">viewing</font></code><font face="Quicksand">
		y </font><code><font face="Quicksand">client</font></code><font face="Quicksand">,
		</font><code><font face="Quicksand">propertyForRent</font></code><font face="Quicksand">).</font></p>
	</ul>
	<li><p><strong><font face="Quicksand">Índices:</font></strong></p>
	<ul>
		<li><p><font face="Quicksand">Crear </font><code><font face="Quicksand">INDEX</font></code><font face="Quicksand">
		en columnas clave usadas en </font><code><font face="Quicksand">JOIN</font></code><font face="Quicksand">,
		</font><code><font face="Quicksand">WHERE</font></code><font face="Quicksand">
		o </font><code><font face="Quicksand">ORDER BY</font></code><font face="Quicksand">.</font></p>
	</ul>
	<li><p><strong><font face="Quicksand">GRANT:</font></strong></p>
	<ul>
		<li><p><font face="Quicksand">Crear roles de acceso con </font><code><font face="Quicksand">GRANT</font></code><font face="Quicksand">
		para separar permisos de lectura/escritura.</font></p>
	</ul>
	<li><p><strong><font face="Quicksand">Diseño ACID:</font></strong></p>
	<ul>
		<li><p><font face="Quicksand">Asegurar que las operaciones sean
		atómicas, consistentes, aisladas y duraderas.</font></p>
	</ul>
</ul>
<p><strong><font face="Quicksand">Entrega Final:</font></strong></p>
<ul>
	<li><p><font face="Quicksand">Archivo </font><code><font face="Quicksand">.sql</font></code><font face="Quicksand">
	modificado (</font><code><font face="Quicksand">dreamhome_final.sql</font></code><font face="Quicksand">)
	</font><font face="Quicksand">o sistema integrado via web indicando
	que ya se encuentra con las modificaciones solicitadas.</font></p>
	<li><p><font face="Quicksand">Informe explicativo max 2 hojas (PDF)
	con los cambios realizados y decisiones de diseño.</font></p>
</ul>
<p><strong><font face="Quicksand">Rúbrica de Evaluación (100
puntos):</font></strong></p>

Criterio | Puntaje
-- | --
Restricciones 				de integridad aplicadas | 20 				pts
Claves 				foráneas correctamente implementadas | 15 				pts
CHECK 				y UNIQUE aplicados correctamente | 10 				pts
Índices 				para optimizar consultas | 10 				pts
Vistas 				SQL con consultas combinadas | 10 				pts
Uso 				correcto de GRANT y roles | 10 				pts
Operaciones 				ACID verificadas | 10 				pts
Informe 				claro, bien estructurado | 15 				pts


<p><br/>
<br/>

</p>
<p><strong><font face="Quicksand">Fecha de entrega:</font></strong><font face="Quicksand">
Lunes </font><font face="Quicksand">16</font><font face="Quicksand">
de ju</font><font face="Quicksand">nio</font><font face="Quicksand">
a las 23:59 hrs.</font></p>
<p><strong><font face="Quicksand">Formato de entrega:</font></strong><font face="Quicksand">
</font><font face="Quicksand">archivos .sql o sistema integrado vía
web</font></p>
</body>
</html>�