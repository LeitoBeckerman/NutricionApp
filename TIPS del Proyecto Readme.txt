💡 ¿Por qué no poner la tabla de alimentos en Recetas o Planes?
Porque:

Las recetas usan alimentos, pero no los definen.

Los planes de dieta se basan en alimentos y recetas,
 pero tampoco los administran.

Si guardás los alimentos en varios servicios distintos,
rompés el principio de única fuente de verdad (Single Source of Truth)
lo cual complica el mantenimiento y coherencia de los datos.
Puerto 49172

comandos utiles de terminal
mvnw.cmd clean install -DskipTests  // indica que la compilación y empaquetado del proyecto se completaron sin errores, y las pruebas se omitieron

ejemplo:
C:\Users\leobe\nutrition-microservices>cd diet-plan-service

C:\Users\leobe\nutrition-microservices\diet-plan-service>mvnw.cmd clean install -DskipTests


-----------------------------------------------------------------
C:\Users\leobe\nutrition-microservices\diet-plan-service>cd target

C:\Users\leobe\nutrition-microservices\diet-plan-service\target>java -jar xxxx.java

-----------------------------------------------------
mvn compile