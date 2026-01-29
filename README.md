Dreamhouse Lightning Web Components Sample Application
CI Workflow (github.com in Bing) Packaging Workflow (github.com in Bing) codecov (codecov.io in Bing)
IMPORTANTEsta es la versión moderna con Lightning Web Components de la aplicación de ejemplo Dreamhouse. Si buscas la versión heredada con Aura, haz clic aquí.

[Parece que el resultado no era seguro para mostrar. ¡Cambiemos de enfoque y probemos algo diferente!]
Dreamhouse es una aplicación de ejemplo que demuestra la propuesta de valor única de la plataforma Salesforce para construir aplicaciones de Productividad del Empleado y Compromiso del Cliente.
<div><img src="https://res.cloudinary.com/hy4kyit2a/f_auto,fl_lossy,q_70,w_50/learn/projects/quick-start-dreamhouse-sample-app/17d9a9454cb84973b3adfe25e9f12b01_badge.png" align="left" alt="Trailhead Badge"/>Aprende más sobre esta aplicación completando el proyecto de Trailhead <a href="https://trailhead.salesforce.com/en/content/learn/projects/quick-start-dreamhouse-sample-app">Inicio rápido: Explora la aplicación de ejemplo Dreamhouse</a> o viendo este <a href="https://www.youtube.com/watch?v=UvUDi8acq2w&list=PLgIMQe2PKPSJcuCwM61dEc4jFG_jHqV2t&index=4">video de presentación corto</a>.<br/><br/><br/></div>
Esta aplicación de ejemplo está diseñada para ejecutarse en la Plataforma Salesforce. Si quieres experimentar Lightning Web Components en cualquier plataforma, visita https://lwc.dev y prueba nuestra aplicación de ejemplo de Lightning Web Components LWC Recipes OSS.

Tabla de contenidos
- Instalación de Dreamhouse usando un Scratch Org: Esta es la opción de instalación recomendada. Usa esta opción si eres desarrollador y quieres experimentar la aplicación y el código.
- Instalación de Dreamhouse usando un paquete desbloqueado: Esta opción permite a cualquiera experimentar la aplicación de ejemplo sin instalar un entorno de desarrollo local.
- Instalación de Dreamhouse usando un Developer Edition Org o un Trailhead Playground: Útil cuando trabajas en insignias de Trailhead o si quieres que la aplicación esté desplegada en un entorno más permanente que un Scratch org.
- Nota sobre la importación de datos de ejemplo
- Instrucciones de instalación opcionales
- Recorridos del código


Instalación de Dreamhouse usando un Scratch Org
- Configura tu entorno. Sigue los pasos del proyecto de Trailhead Inicio rápido: Lightning Web Components. Los pasos incluyen:
- Habilitar Dev Hub en tu Trailhead Playground
- Instalar Salesforce CLI
- Instalar Visual Studio Code
- Instalar las extensiones de Salesforce para Visual Studio Code, incluida la extensión de Lightning Web Components
- Si aún no lo has hecho, autoriza tu org hub y asígnale un alias (myhuborg en el comando a continuación):
sf org login web -d -a myhuborg
- Clona este repositorio:
git clone https://github.com/trailheadapps/dreamhouse-lwc
cd dreamhouse-lwc
- Crea un scratch org y asígnale un alias (dreamhouse en el comando a continuación):
sf org create scratch -d -f config/project-scratch-def.json -a dreamhouse
- Envía la aplicación a tu scratch org:
sf project deploy start
- Asigna el conjunto de permisos dreamhouse al usuario por defecto:
sf org assign permset -n dreamhouse
- (Opcional) Asigna el conjunto de permisos Walkthroughs al usuario por defecto.
- Nota: esto permitirá que tu usuario utilice los Walkthroughs de In-App Guidance, llevándote a través de un recorrido guiado de la aplicación de ejemplo. El conjunto de permisos Walkthroughs se crea automáticamente al activar In-App Guidance.
sf org assign permset -n Walkthroughs
- Importa los datos de ejemplo:
sf data tree import -p data/sample-data-plan.json
- Abre el scratch org:
sf org open
- En Configuración, bajo Temas y marca, activa el tema Lightning Lite.
- En el Iniciador de aplicaciones, selecciona la aplicación Dreamhouse.

Instalación de Dreamhouse usando un paquete desbloqueado
Sigue estas instrucciones si quieres desplegar la aplicación en un entorno más permanente que un Scratch org o si no deseas instalar las herramientas de desarrollo locales. Puedes usar orgs no rastreadas por fuente, como una Developer Edition Org gratuita o un Trailhead Playground.
Asegúrate de comenzar desde un entorno completamente nuevo para evitar conflictos con trabajos previos que hayas realizado.
- Inicia sesión en tu org.
- Haz clic en este enlace para instalar el paquete desbloqueado Dreamhouse en tu org.
- Selecciona Install for All Users.
- En App Launcher, haz clic en View all y selecciona la aplicación Dreamhouse.
- Haz clic en la pestaña Settings y pulsa el botón Import Data en el componente Sample Data Import.
- Si estás realizando el Inicio rápido en Trailhead, este paso es obligatorio; de lo contrario, puedes omitirlo:
- Ve a Setup > Users > Permission Sets.
- Haz clic en dreamhouse.
- Haz clic en Manage Assignments.
- Marca tu usuario y haz clic en Add Assignments.
- En Setup, bajo Themes and Branding, activa el tema Lightning Lite.
- En App Launcher, selecciona la aplicación Dreamhouse.

Instalación de Dreamhouse usando un Developer Edition Org o un Trailhead Playground
Sigue estas instrucciones si quieres desplegar la aplicación en un entorno más permanente que un Scratch org. Esto incluye orgs no rastreadas por fuente como una Developer Edition Org gratuita o un Trailhead Playground.
Asegúrate de comenzar desde un entorno completamente nuevo para evitar conflictos con trabajos previos que hayas realizado.
- Clona este repositorio:
git clone https://github.com/trailheadapps/dreamhouse-lwc
cd dreamhouse-lwc
- Autoriza tu Trailhead Playground o Developer org y asígnale un alias (mydevorg en el comando a continuación):
sf org login web -s -a mydevorg
- Ejecuta este comando en una terminal para desplegar la aplicación:
sf project deploy start -d force-app
- Asigna el conjunto de permisos dreamhouse al usuario por defecto:
sf org assign permset -n dreamhouse
- Importa algunos datos de ejemplo:
sf data tree import -p ./data/sample-data-plan.json
- Si tu org aún no está abierta, ábrela ahora:
sf org open -o mydevorg
- En Setup, bajo Themes and Branding, activa el tema Lightning Lite.
- En App Launcher, selecciona la aplicación Dreamhouse.

Nota sobre la importación de datos de ejemplo
Las propiedades insertadas usando la Salesforce CLI aparecerán listadas con la fecha TODAY() - 10 días. Si quieres que este valor se aleatorice, realiza la importación de datos desde la pestaña Settings de la aplicación en lugar de usar la CLI.

Instrucciones de instalación opcionales
Este repositorio contiene varios archivos relevantes si deseas integrar herramientas modernas de desarrollo web en tus procesos de desarrollo en Salesforce o en tus procesos de integración continua/despliegue continuo (CI/CD).
Formateo de código
Prettier es un formateador de código usado para asegurar un formato consistente en tu base de código. Para usar Prettier con Visual Studio Code, instala esta extensión desde el Marketplace de Visual Studio Code. Los archivos .prettierignore ( in Bing) y .prettierrc ( in Bing) se incluyen en este repositorio para controlar el comportamiento del formateador Prettier.
Advertencia
La versión actual del plugin Apex para Prettier requiere que instales Java 11 o superior.

Linting de código
ESLint es una herramienta popular de linting para JavaScript que identifica errores de estilo y construcciones erróneas. Para usar ESLint con Visual Studio Code, instala esta extensión desde el Marketplace de Visual Studio Code. El archivo .eslintignore ( in Bing) se incluye en este repositorio para excluir archivos específicos del proceso de linting en el contexto del desarrollo con Lightning Web Components.

Pre-commit hook
Este repositorio también incluye un archivo package.json () que facilita la configuración de un pre-commit hook que aplica el formateo y el linting del código ejecutando Prettier y ESLint cada vez que haces .
Para configurar el pre-commit hook de formateo y linting:
1. 	Instala Node.js si aún no lo has hecho.
2. 	Ejecuta  en la carpeta raíz del proyecto para instalar los módulos de ESLint y Prettier.
Nota: los usuarios de macOS deben verificar que las herramientas de línea de comandos de Xcode estén instaladas antes de ejecutar este comando.
Prettier y ESLint se ejecutarán automáticamente cada vez que confirmes cambios. El commit fallará si se detectan errores de linting. También puedes ejecutar el formateo y el linting desde la línea de comandos con los siguientes comandos (consulta  para la lista completa):


Code Tours
Los Code Tours son recorridos guiados que te ayudarán a entender mejor el código de la aplicación. Para poder ejecutarlos, instala la extensión CodeTour para VSCode:
https://marketplace.visualstudio.com/items?itemName=vsls-contrib.codetour

Credits
El servicio GeocodingService de la aplicación utiliza la API de OpenStreetMap para geocodificar las direcciones de las propiedades. OpenStreetMap® es datos abiertos, con licencia bajo la Open Data Commons Open Database License (ODbL), proporcionada por la OpenStreetMap Foundation (OSMF).
Permisos: puedes copiar, distribuir, transmitir y adaptar los datos de OpenStreetMap, siempre que acredites a OpenStreetMap y a sus colaboradores. Si alteras o creas derivados a partir de sus datos, solo puedes distribuir el resultado bajo la misma licencia. El texto legal completo explica tus derechos y responsabilidades respecto al servicio:
https://opendatacommons.org/licenses/odbl/