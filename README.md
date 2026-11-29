<p align="center">
  <img src="assets/Chapter-1/UPC_logo_transparente.png" alt="UPC" width="120">
</p>

<div align="center">

---

<p><strong><big>Universidad Peruana de Ciencias Aplicadas</big></strong></p>
<p><strong>Ingeniería de Software</strong></p>
<p><strong>Ingenieria de Sistemas de Información</strong></p>
<p><strong><big>Periodo: </big></strong>2026-20<p>
<p><strong><big>Curso: </big></strong>1ASI0787 | Base de datos</p>
<p><strong><big>NRC: </big></strong>15869</p>
<p><strong><big>Docente: </big></strong> Rafael Oswaldo Castro Veramendi</p>

---

<p><strong><big>Informe del Trabajo Final</big></strong></p>

<p><strong><big>Nombre del startup</big></strong> Heliosync Technologie</p>

<p><strong><big>Nombre del producto</big></strong> SolarPulse IoT</p>

<p><strong><big>Relacion integrantes</big></strong></p>

| Código     | Apellidos y Nombres                   |
|------------|---------------------------------------|
| U20211A574 | Navarro Flores Renzo Jesus            |
| U20221f624 | Bravo Castillo Rojo Miguel Alejandro  |
| U20241B647 | Quispe Vargas Juan Carlos             |
| U202410464 | Martínez Zeta José Alonso             |
| U20221A006 | Soto Vásquez, María Fernanda          |

</div>

<div style="page-break-before: always;"></div>

# Registro de versiones

<table>
    <thead>
        <tr>
            <th>Versión</th>
            <th>Fecha</th>
            <th>Autores</th>
            <th>Descripción de modificaciones</th>
        </tr>
        <tbody>
            <tr>
                  <td rowspan="5" style="text-align: center; vertical-align: middle;"><b>TP1</b></td>
                  <td style="vertical-align: middle;">14/09/2026</td>
                  <td>
                    <ul style="margin: 0; padding-left: 30px;">
                    <li>Renzo Jesus, Navarro Flores</li>
                    <li>Miguel Alejandro, Bravo Catillo Rojo</li>
                    <li>Juan Carlo, Quispe Vargas</li>
                    <li>José Alonso, Martínez Zeta</li>
                    <li>María Fernanda, Soto Vásquez</li>
                    </ul>
                  </td>
                  <td>Desarrollo de nuestro diseño complementario de la base de datos de SolarPulse IoT en base a las entrevistas obtenidas, se plantea el diseño del diagrama de entidad-relación lógico, diagrama de entidad-relación físico y se determina que software de base de datos vamos a usar.
                  </td>
            </tr>
        </tbody>
        <tbody>
            <tr>
                  <td rowspan="5" style="text-align: center; vertical-align: middle;"><b>TF1</b></td>
                  <td style="vertical-align: middle;">14/09/2026</td>
                  <td>
                    <ul style="margin: 0; padding-left: 30px;">
                    <li>Renzo Jesus, Navarro Flores</li>
                    <li>Miguel Alejandro, Bravo Catillo Rojo</li>
                    <li>Juan Carlo, Quispe Vargas</li>
                    <li>José Alonso, Martínez Zeta</li>
                    <li>María Fernanda, Soto Vásquez</li>
                    </ul>
                  </td>
                  <td>Se realizaron las correcciones pertinentes de nuestros diagramas para realizar las exportaciones a los sistema de gestión de bases de datos relacional (SQL) y no relacional (NoSQL). Posteriormente se haces las consultas y los diagramas en el sistema de MSSQL y Mongodb para poder evaluar los pro y contras que tiene cada sistema al momento de manejar nuestros datos.</td>
            </tr>
        </tbody>
    </thead>
</table>


# Project Report Collaboration Insights

**URL del repositorio del informe:** https://github.com/SolarPulse-IoT/SolarPulse_IoT_Report

### TP1

**Descripción de la colaboración en la elaboración del informe:**

Para el Trabajo Parcial, el equipo de SolarPulse IoT organizó la elaboración del informe mediante la asignación de tareas a cada integrante, distribuidas por capítulos y apartados. Se coordinaron los avances, se identificaron contenidos pendientes y se acordaron ajustes en las entrevistas, Requisitos funcional y no funcionales, diseños dos diagramas de bases de datos en .erd y diseñar del modelado fisico llevado SQL Server. Asimismo, se asignó la preparación de la carátula, el índice y la estructura del Student Outcome en el documento Markdown. Esta distribución de responsabilidades facilitó el seguimiento de las tareas y la integración de los aportes del equipo para la entrega.

### TF1

**Descripción de la colaboración en la elaboración del informe:**

Para el Trabajo Final, el equipo de SolarPulse IoT distribuyó la elaboración del informe según las secciones de diseño e implementación de las bases de datos relacional y no relacional. La colaboración incluyó la revisión de los modelos físico y documental, la validación de tablas y colecciones, la integración de los patrones de modelado y la organización de los scripts de creación en el documento Markdown. Además, los integrantes coordinaron la documentación de evidencias, diagramas, pruebas de integridad y rendimiento, así como la revisión final de la estructura y el contenido para asegurar su coherencia.

<div style="page-break-before: always;"></div>

# Tabla de Contenido

- [Registro de versiones](#registro-de-versiones)
- [Tabla de contenidos](#tabla-de-contenido)
- [Student outcome](#student-outcome)
- [CAPÍTULO I: INTRODUCCIÓN](#capítulo-i-introducción)
  - [1.1. Startup profile](#11-startup-profile)
    - [1.1.1. Descripción de startup](#111-descripción-de-startup)
    - [1.1.2. Perfiles de integrantes del grupo](#112-perfiles-de-integrantes-del-grupo)
  - [1.2. Solution Profile](#12-solution-profile)
    - [1.2.1. Antecedentes y problemáticas](#121-antecedentes-y-problemáticas)
    - [1.2.2. Propuestas de valor](#122-propuestas-de-valor)
  - [1.3. Segmentos objetivo](#13-segmentos-objetivo)
- [CAPÍTULO II: RECOPILACIÓN Y ANÁLISIS DE REQUISITOS](#)
  - [2.1. Entrevistas](#21-entrevistas)
    - [2.1.1 Diseño de entrevistas](#211-diseño-de-entrevistas)
    - [2.1.2. Registro de entrevistas](#212-registro-de-entrevistas)
    - [2.1.3. Análisis de entrevistas](#213-análisis-de-entrevistas)
  - [2.2. Requisitos](#22-requisitos)
    - [2.2.1. Requisitos funcionales](#requisitos-funcionales)
    - [2.2.2. Requisitos No funcionales](#requisitos-no-funcionales)
- [CAPÍTULO III: DISEÑO DE BASE DE DATOS](#capítulo-iii-diseño-de-base-de-datos)
  - [3.1. Entidades](#31-entidades)
  - [3.2. Atributos](#32-atributos)
  - [3.3. Enfoque relacional](#33-enfoque-relacional)
    - [3.3.1 Diagrama entidad-relación lógico](#331-diagrama-entidad-relación-lógico)
  - [3.4. Enfoque no realacional](#34-enfoque-relacional)
    - [3.4.1. Colecciones](#341-colecciones)
    - [3.4.2. Validación de esquema](#342-validacion-de-esquema)
    - [3.4.3. Patrones de modelo de datos](#343-patrones-de-modelado-de-datos)
- [CAPÍTULO IV: IMPLEMENTACIÓN DE BASE DE DATOS](#capítulo-iv-implementación-de-base-de-datos)
  - [4.1. Sistemas de gestión de base de datos](#41-sistemas-de-gestión-de-base-de-datos)
    - [4.1.1. Evaluación y elección del sistema de gestión de base de datos relacional](#411-evaluación-y-elección-del-sistema-de-gestión-de-base-de-datos-relacional)
    - [4.1.2. Evaluación y elección del sistema de gestión de base de datos no relacional]()
  - [4.2. Diagramas de datos](#42-diagramas-de-datos)
    - [4.2.1. Diagrama entidad-relación físico](#421-diagrama-entidad-relación-físico)
    - [4.2.2. Diagrama de documentos](#422-diagrama-de-documentos)
  - [4.3. Scripts de creación de la base de datos](#43-scripts-de-creación-de-la-base-de-datos)
    - [4.3.1. Scripts de creación y carga de datos de la base de datos relacional](#431-scripts-de-creación-y-carga-de-datos-de-la-base-de-datos-relacional)
    - [4.3.2. Scripts de creación y carga de datos de la base de datos no relacional](#432-scripts-de-creación-y-carga-de-datos-de-la-base-de-datos-no-relacional)
  - [4.4. Consultas](#44-consultas)
    - [4.4.1. Consultas para la base de datos relacional](#441-consultas-para-la-base-de-datos-relacional)
    - [4.4.2. Consultas para la base de datos no relacional](#442-consultas-para-la-base-de-datos-no-relacional)
- [Conclusiones](#conclusiones)
- [BIBLIOGRAFÍA](#bibliografía)
- [ANEXOS](#anexos)

    <div style="page-break-before: always;"></div>


# Student outcome

El curso contribuye al cumplimiento del Student Outcome ABET:

**ABET – EAC - Student Outcome 4**

**Criterio:** La capacidad de reconocer responsabilidades éticas y profesionales en situaciones de ingeniería y hacer juicios informados, que deben considerar el impacto de las soluciones de ingeniería en contextos globales, económicos, ambientales y sociales.

En el siguiente cuadro se describe las acciones realizadas y enunciados de conclusiones por parte del grupo, que permiten sustentar el haber alcanzado el logro del ABET – EAC - Student Outcome 4.

| Criterio específico | Acciones realizadas | Conclusiones |
| --- | --- | --- |
| 7.c1. Actualiza conceptos y conocimientos necesarios para su desarrollo profesional y en especial para su proyecto en soluciones de ingeniería de software. | **Navarro Flores, Renzo Jesus**<br>**TP1:** Lideró la estructuración integral de la documentación del proyecto, garantizando el cumplimiento de los estándares académicos y normativos de tipografía, gramática y formato. Asimismo, desarrolló el Capítulo IV relativo a la implementación del sistema gestor de bases de datos, así como la consolidación de las conclusiones, referencias bibliográficas bajo norma APA y la gestión de anexos técnicos.<br><br>**TF1:** Lideró la implementación y validación de la base de datos relacional en Microsoft SQL Server, asegurando la creación de las 25 tablas, vistas y restricciones de integridad. Asimismo, elaboró las consultas analíticas en T-SQL y redactó las conclusiones del informe.<br><br>**Bravo Castillo Rojo, Miguel Alejandro**<br>**TP1:** Diseñó el Capítulo III correspondiente a la arquitectura de datos, definiendo el catálogo formal de entidades y atributos. Modeló el enfoque relacional del sistema y diseñó el Diagrama Entidad-Relación conceptual basándose en el análisis y extracción sistemática de requerimientos derivados de las entrevistas de campo.<br><br>**TF1:** Refinó el Diagrama Entidad-Relación físico normalizado y sin normalizar. Diseñó la arquitectura de documentos en MongoDB, estableciendo la matriz de 14 colecciones y los patrones de modelado de datos (Embedding, Referencing, Extended Reference y Subset).<br><br>**Quispe Vargas, Juan Carlos**<br>**TP1:** Desarrolló la sección Startup Profile, formulando la visión, misión y propuesta de valor de la organización. Adicionalmente, estructuró los perfiles profesionales de los integrantes del equipo de ingeniería y elaboró la matriz de trazabilidad del Student Outcome.<br><br>**TF1:** Desarrolló la evaluación técnica y comparativa entre los sistemas gestores de bases de datos relacionales (SQL Server, PostgreSQL, MySQL) y no relacionales (MongoDB, Cassandra, DynamoDB), justificando las decisiones de arquitectura.<br><br>**Martínez Zeta, José Alonso**<br>**TP1:** Elaboró la sección Solution Profile, analizando los antecedentes y la problemática del sector mediante el marco W6H. Diseñó las hipótesis de negocio a través del Lean UX Canvas y especificó la matriz de Requisitos No Funcionales garantizando atributos de calidad en escalabilidad, disponibilidad y tiempo de respuesta.<br><br>**TF1:** Implementó las reglas de validación de esquema ($jsonSchema) en MongoDB con nivel de validación estricto y coordinó las pruebas de consistencia de información entre el modelo relacional y el no relacional.<br><br>**Soto Vásquez, María Fernanda**<br>**TP1:** Estructuró el marco de recopilación de requisitos, consolidando el registro formal y el análisis cualitativo de las entrevistas aplicadas. A partir de ello, definió y categorizó la especificación formal de Requisitos Funcionales (Historias de Usuario) vinculados a sus entidades dominio.<br><br>**TF1:** Construyó y ejecutó las consultas complejas y pipelines de agregación en MongoDB, además de elaborar el diagrama de documentos y la tabla de correspondencia entre el modelo relacional y NoSQL.<br><br>**Adriel Jose, Flores Masias**<br>**TP1:** Diseñó e implementó la estrategia de campo para el levantamiento de información en los segmentos objetivo. Planificó la batería de preguntas de las entrevistas y coordinó la producción audiovisual y empaquetado del material de exposición validado para el informe final. | **TP1:** El equipo demostró una sólida integración de los fundamentos de la ingeniería de software al abordar de manera integral el análisis, modelado y diseño de la solución para SolarPulse IoT durante la entrega TP1. Asimismo, la rigurosa validación de requisitos, el cumplimiento de las normativas del informe y la correcta estructuración conceptual, lógica y relacional de la arquitectura de datos garantizan una base técnica de alto nivel académico y alineada con las mejores prácticas del sector.<br><br>**TF1:** El equipo demostró un dominio avanzado en la implementación práctica y comparativa de soluciones de almacenamiento de datos tanto relacionales (MSSQL) como no relacionales (MongoDB). La correcta aplicación de patrones de diseño NoSQL, la optimización de consultas complejas y la rigurosa validación de esquemas consolidan una arquitectura robusta y escalable para la telemetría y gestión de SolarPulse IoT. |
| 7.c2. Reconoce la necesidad del aprendizaje permanente para el desempeño profesional y el desarrollo de proyectos en soluciones de tecnologías de ingeniería de software. | **Navarro Flores, Renzo Jesus**<br>**TP1:** Comprendí la importancia de la mejora continua al estructurar integralmente el proyecto, asegurando la calidad y el rigor técnico en la documentación y en la validación del capítulo final.<br><br>**TF1:** Profundicé en la optimización de scripts DDL y DML en SQL Server, aprendiendo a estructurar consultas complejas en T-SQL para auditar el rendimiento del sistema.<br><br>**Bravo Castillo Rojo, Miguel Alejandro**<br>**TP1:** Asumí el reto de investigar y profundizar en el diseño conceptual y relacional de bases de datos, reconociendo la necesidad de actualizar mis competencias para modelar requerimientos complejos.<br><br>**TF1:** Investigué los patrones avanzados de modelado documental en MongoDB, comprendiendo cómo transformar esquemas relacionales a estructuras BSON eficientes.<br><br>**Quispe Vargas, Juan Carlos**<br>**TP1:** Valoré la necesidad del aprendizaje autónomo al investigar a fondo la definición de perfiles de startup y modelos de negocio tecnológicos aplicados a la ingeniería.<br><br>**TF1:** Analicé los criterios de evaluación de SGBD en el mercado actual, fortaleciendo mi capacidad de tomar decisiones tecnológicas fundamentadas en costo y rendimiento.<br><br>**Martínez Zeta, José Alonso**<br>**TP1:** Identifiqué la importancia de mantenerme actualizado en metodologías de diseño y análisis de requerimientos no funcionales para asegurar la viabilidad de la solución.<br><br>**TF1:** Aprendí a implementar gobernanza e integridad de datos en bases de datos NoSQL mediante la aplicación estricta de reglas $jsonSchema.<br><br>**Soto Vásquez, María Fernanda**<br>**TP1:** Desarrollé habilidades de análisis crítico al estructurar el levantamiento y procesamiento de entrevistas, reconociendo el valor del aprendizaje continuo en la ingeniería de requisitos.<br><br>**TF1:** Adquirí conocimientos en el uso del framework de agregación de MongoDB para procesar métricas en tiempo real y diseñar la representación de documentos.<br><br>**Adriel Jose, Flores Masias**<br>**TP1:** Comprendí la necesidad de adaptabilidad y búsqueda constante de información técnica para validar perfiles de usuario y diseñar presentaciones efectivas. | **TP1:** A través del trabajo colaborativo en el TP1, los integrantes reconocieron y ejercitaron el aprendizaje autónomo al investigar y profundizar en metodologías Lean UX, perfiles de negocio y modelado relacional de datos aplicados a la solución.<br><br>**TF1:** Durante el hito TF1, el grupo asumió con éxito el aprendizaje autónomo de tecnologías NoSQL (MongoDB) y la profundización en SQL Server. Esta experiencia permitió al equipo comparar ambos paradigmas, entender sus escenarios de aplicación y adoptar mejores prácticas de diseño documental e integridad transaccional. |

<div style="page-break-before: always;"></div>

# CAPÍTULO I: INTRODUCCIÓN

## 1.1. Startup profile

En esta sección, se presenta una descripción detallada de la startup, incluyendo su misión, visión y valores fundamentales así como una descripción de los integrantes que la conforman.

### 1.1.1. Descripción de startup

Somos “Heliosync Technologie” una Startup de base tecnológica especializada en telemetría IoT y arquitecturas de datos en la nube para optimizar activos fotovoltaicos distribuidos en tiempo real.
|Misión|Visión|
|------|------|
|Maximizar la eficiencia operativa y el retorno de inversión de instalaciones solares residenciales, comerciales e industriales mediante la centralización de datos IoT, analítica predictiva y gestión automatizada del mantenimiento.|Consolidarse como el ecosistema estándar de observabilidad e inteligencia operativa para microrredes y sistemas solares distribuidos en América Latina, acelerando la transición hacia matrices energéticas descarbonizadas y confiables.|

<div style="page-break-before: always;"></div>

### 1.1.2. Perfiles de integrantes del grupo

<table>
  <tr>
    <th colsan="2">Navarro Flores, Renzo Jesus</th>
  </tr>
  <tr>
    <td>
      <img src="assets/Chapter-1/Foto Renzo.png" alt="Fotografia de Renzo Navarro" width="300px">
    </td>
    <td>
      <b>Codigo:</b> u20211a574<br>
      <b>Carrera:</b> Ingenieria de Software<br>
      Soy estudiante de Ingeniería de Software en la Universidad Peruana de Ciencias Aplicadas. Cuento con conocimientos de desarrollo de documentación, requisitos y requerimientos, arquitectura de software y manejo de redes con cisco packet tracer y arduino. Dentro de SolarPulse IoT, aportaré mi lógica de análisis para buscar vulnerabilidades en el sistema y preparar contramedidas, responsabilidad y trabajo colaborativo.
    </td>
  </tr>

  <tr>
    <th colsan="2">Bravo Castillo Rojo, Miguel Alejandro</th>
  </tr>

  <tr>
    <td>
      <img src="assets/Chapter-1/FotoMiguel.png" alt="Fotografia Miguel Bravo" width="300px">
    </td>
    <td>
      <b>Codigo:</b> u20221f624<br>
      <b>Carrera:</b> Ingenieria de Software<br>
      Estudiante de la carrera de ingeniería de Software siento que puedo aportar al equipo con mis conocimientos acerca ux/ui y conocimientos en el lenguaje de programación C++ además siendo autocrítico con nuestra iniciativa para asi poder alcanzar un alto grado de satisfacción en el proyecto.
  </tr>

  <tr>
    <th colsan="2">Martínez Zeta, José Alonso</th>
  </tr>

  <tr>
    <td>
      <img src="assets/Chapter-1/FotoAlonso.png" alt="Fotografia Jose Martinez" width="300px">
    </td>
    <td>
      <b>Codigo:</b> U202410464<br>
      <b>Carrera:</b> Ingenieria de Software<br>
      Poseo conocimientos en los lenguajes de programación C++, Python, y JS. Tambien tengo una capacidad analita buena, creatividad y adaptabilidad, los cuales me ayudaran al desarrollo de mi carrera y experiencia.
  </tr>


  <tr>
    <th colsan="2">Soto Vásquez, María Fernanda</th>
  </tr>

  <tr>
    <td>
      <img src="assets/Chapter-1/FotoMaria.png" alt="Fotografia Maria Soto" width="300px">
    </td>
    <td>
      <b>Codigo:</b> U20221a006<br>
      <b>Carrera:</b> Ingenieria de Software<br>
      Me considero una estudiante comprometida y responsable, con muchas ganas de seguir aprendiendo y creciendo tanto a nivel académico como personal. Me gusta trabajar en equipo, aportar ideas y apoyar a mis compañeros para lograr objetivos en conjunto.
  </tr>

  <tr>
    <th colsan="2">Quispe Vargas, Juan Carlos</th>
  </tr>

  <tr>
    <td>
      <img src="assets/Chapter-1/Foto Juan.png" alt="Fotografia Juan Quispe" width="300px">
    </td>
    <td>
      <b>Codigo:</b> U20241N647<br>
      <b>Carrera:</b> Ingenieria de Software<br>
      Conocimientos en C++, Python, estructuras de datos, algoritmos, bases de datos, redes, arquitectura de computadores y desarrollo de software. Capacidad para resolver problemas, analizar requerimientos y desarrollar proyectos académicos aplicando fundamentos de ingeniería de software.
  </tr>

   <tr>
    <th colsan="2">Flores Masias, Adriel Jose</th>
  </tr>

  <tr>
    <td>
      <img src="assets/Chapter-1/Foto Adriel.png" alt="Fotografia Adriel Flores" width="300px">
    </td>
    <td>
      <b>Codigo:</b> U202313231<br>
      <b>Carrera:</b> Ingenieria de Software<br>
      Cuento con conocimientos en lenguaje C++,  python, sql. Además cuento con la habilidad de ser comprometido con lo que hago y de poder anteponerme ante cualquier situación difícil de manejar tanto académico como situacional.
  </tr>

</table>

## 1.2. Solution Profile

En esta sección se describe el perfil de la solución propuesta, incluyendo los antecedentes y la problemática que aborda. Además, se usó la técnica de las 5W y 2H para comprender mejor el contexto y las necesidades del usuario. Finalmente, se desarrolló el proceso Lean UX para definir las posibles características y funcionalidades de la solución.

### 1.2.1. Antecedentes y problemáticas

#### A. Quiénes están involucrados (who)

Afecta principalmente a empresas instaladoras de paneles solares, técnicos de mantenimiento de campo y propietarios de activos fotovoltaicos (ya sean pymes comerciales o familias residenciales).

#### B. Qué problema resuelve la solución (What)

Existe una carencia de visibilidad operativa granular en los sistemas fotovoltaicos, lo que impide detectar a tiempo caídas de eficiencia y fallas tempranas en paneles específicos.

#### C. Cuándo ocurre el problema (When)

Ocurre de manera continua durante la operación diaria de los paneles solares, específicamente en el periodo entre que ocurre una falla silenciosa (como acumulación de suciedad o degradación térmica) y el momento en que se detecta en la facturación o revisión.

#### D. Dónde ocurre el problema (where)

En instalaciones de sistemas solares distribuidos en América Laina, con un enfoque inicial en Lima Metropolitana, donde factores climáticos como alta humedad, polvo y hollín urbano afectan los paneles.

#### E. Por qué es relevante este problema (Why)

Porque las soluciones actuales provistas por los fabricantes de inversores son cerradas, no interoperables y solo detectan anomalías a nivel macro. Esto oculta fallas individuales a nivel de panel y evita un diagnóstico preciso.

#### F. Cómo se gestiona actualmente el problema (How)

El problema se manifiesta mediante pérdidas energéticas que pasan desapercibidas y obligan a los instaladores a realizar visitas técnicas “a ciegas” para diagnosticar problemas en toda la red, saturando a las cuadrillas de mantenimiento.

#### G. Cuánto impacta el problema (How much)

- **Inversión:** Comprende los costos de sensores físicos, conectividad (celular o satelital) y consumo de computación en la nube para consolidar un centro de datos unificado en tiempo real. Los costos de sensores IoT, dispositivos de borde y plataformas SaaS han disminuido entre 60% y 70% desde 2015, haciendo económicamente viable el monitoreo granular incluso en instalaciones pequeñas. Las plataformas basadas en nube típicamente cuestan entre USD 0.50 y 2.00 por kW al año, y reducen el costo total de propiedad entre 30% y 40% frente a soluciones on‑premise en períodos de cinco años. Para instalaciones comerciales, los sistemas completos de monitoreo suelen requerir inversiones de entre USD 5,000 y 25,000, dependiendo de la complejidad y el nivel de granularidad.
- **Retorno/Impacto:** La implementación de un sistema de monitoreo panel por panel con capacidades predictivas se traduce en una reducción de hasta un 30–35% en los costos de operación y mantenimiento (O&M) frente a estrategias reactivas, gracias a la disminución de fallas no planificadas y a una mejor programación de las intervenciones. Asimismo, permite un incremento de hasta un 5% en la producción energética anual (yield), con potenciales mayores (5–15%) en instalaciones con sombreado parcial, suciedad o configuraciones complejas. Esta optimización tecnológica posibilita migrar de una gestión reactiva a una estrategia predictiva basada en inteligencia artificial y sensores IoT, lo que reduce los costos de mantenimiento entre un 8% y un 12% en comparación con esquemas preventivos tradicionales. De este modo, se maximiza el retorno de inversión (ROI) y se mitiga el riesgo financiero de los proyectos fotovoltaicos distribuidos.

### 1.2.2. Propuestas de valor

En el desarrollo de productos digitales y plataformas IoT, el principal riesgo no radica en la complejidad técnica de conectar sensores a una base de datos, sino en construir un sistema con funcionalidades que el mercado no esté dispuesto a adoptar o pagar. Los enfoques tradicionales de diseño basados en extensos documentos de requisitos asumen certezas operativas que, en etapas tempranas, son solo suposiciones sin validar.

Para el desarrollo de SolarPulse IoT, adoptamos el marco del Lean UX Canvas (propuesto por Jeff Gothelf) por tres razones fundamentales:

- Enfoque centrado en resultados (Outcomes sobre Outputs): Cambia la prioridad de "cuántas tablas o pantallas programamos" a "qué impacto real generamos" (como reducir el tiempo de detección de fallas o los costos de mantenimiento correctivo).
- Mitigación de riesgos mediante hipótesis: Permite estructurar la interoperabilidad de hardware, la telemetría granular y el modelo de negocio SaaS como supuestos contrastables antes de comprometer recursos masivos de ingeniería.
- Alineación continua con el usuario real: Conecta las necesidades operativas de instaladores, técnicos y dueños de activos directamente con el diseño de la arquitectura de datos, asegurando un ciclo rápido de retroalimentación, aprendizaje y validación de valor en el mercado.

#### Business Problem (Problema del Negocio)

El despliegue de sistemas fotovoltaicos distribuidos carece de visibilidad operativa granular. Las soluciones actuales de los fabricantes de inversores son cerradas, no interoperables y solo detectan anomalías a nivel macro, ocultando fallas individuales como acumulación de suciedad (soiling), microfisuras o degradación térmica.

Esto genera pérdidas silenciosas de entre 8% y 15% en la generación energética anual, encarece el mantenimiento correctivo hasta en un 30% frente al preventivo y prolonga el tiempo medio de detección de fallas (MTTD) de 15 a 45 días, erosionando el ROI del usuario y saturando a los instaladores con visitas técnicas a ciegas.

#### Business Outcomes (Resultados del Negocio)

**Adopción:** Lograr que el 60% de los nuevos clientes de empresas instaladoras (EPCs) aliadas se den de alta en el SaaS durante los primeros 6 meses.
Retención (Bajo Churn): Mantener un churn rate mensual menor al 1.5%, impulsado por el valor continuo del historial de fallas y mantenimientos.
Expansión B2B: Captar al menos 15 empresas instaladoras/mantenedoras en el primer año que gestionen carteras de más de 50 instalaciones activas en la plataforma.
Métricas de Salud Operativa: Reducir el tiempo promedio de diagnóstico remoto de incidencias técnicas en un 70%.

#### Users & Customers (Usuarios y Clientes)

Cliente B2B (Comprador principal): Empresas instaladoras de paneles solares (EPCs) y gestores de mantenimiento de activos que administran flotas fotovoltaicas.

Usuario Técnico (Operativo): Ingenieros de campo y técnicos de soporte solar que necesitan diagnosticar la causa raíz de las averías antes de desplazarse.

Usuario Final / Propietario (B2C o B2B corporativo): Dueños de viviendas o gerentes de operaciones en pymes que buscan proteger su inversión y validar el ahorro en su factura eléctrica.

#### User Outcomes & Benefits (Beneficios para el Usuario)

Para el Instalador/Técnico: Reducción de visitas en falso (truck rolls) y optimización de cuadrillas gracias a diagnósticos que identifican el panel y sensor exacto con fallo.

Para el Propietario/Inversor: Garantía de máxima generación energética diaria, alertas tempranas al teléfono antes de pérdidas acumuladas y reportes claros de CO2 evitado y ahorro monetario.

Transparencia: Registro fidedigno del historial técnico y costos de cada mantenimiento para validar garantías de equipos.

#### Solutions (Ideas de Solución)

Motor de Ingestión Agnóstico IoT: Recepción de telemetría (voltaje, corriente, temperatura) vía MQTT/HTTPS y persistencia estructurada en base de datos (paneles, sensores, mediciones).

Algoritmo de Detección de Anomalías: Comparación en tiempo real entre paneles de un mismo arreglo para levantar registros automáticos en fallas ante caídas de potencia o sobrecalentamiento.

Módulo Operativo de Mantenimiento: Interfaz para que el instalador asigne órdenes de trabajo a técnicos, documente repuestos, registre costos y cierre incidencias.

Dashboard Multi-Inquilino (SaaS): Vistas diferenciadas con métricas financieras y ambientales para el dueño, y telemetría avanzada por string/panel para la empresa operadora.

#### Hypotheses (Hipótesis)

H1 (Interoperabilidad): Creemos que centralizar datos de múltiples marcas en una sola base de datos normalizada resolverá la fragmentación para las empresas instaladoras. Sabremos que tuvimos éxito cuando el 75% de las empresas piloto conecte al menos dos marcas de hardware distintas en un mismo panel.

H2 (Eficiencia Operativa): Creemos que alertar sobre desvíos térmicos y caídas de corriente a nivel panel reducirá el gasto operativo (OPEX). Sabremos que tuvimos éxito cuando el costo de visitas de emergencia de los técnicos aliados se reduzca en un 25% en los primeros 90 días de uso.

H3 (Retención de Usuarios): Creemos que mostrar el balance neto entre generación y consumo en tiempo real aumentará el compromiso del dueño del activo. Sabremos que tuvimos éxito cuando el propietario revise la aplicación al menos 3 veces por semana.

#### What’s the Most Important Thing We Need to Learn First? (Supuesto más riesgoso)

¿Están las empresas instaladoras dispuestas a migrar de las aplicaciones gratuitas provistas por los fabricantes de inversores a una suscripción SaaS de terceros a cambio de telemetría granular y diagnósticos predictivos?

#### What’s the Least Amount of Work Needed to Learn It? (MVP / Experimento)

Experimento: Implementar un piloto cerrado con 3 empresas instaladoras medianas monitoreando entre 5 y 10 instalaciones críticas con sensores IoT comerciales de bajo costo ya integrados al esquema central (mediciones y fallas).

Criterio de Validación: Durante 60 días, medir si las alertas automatizadas detectaron al menos 2 anomalías reales no visibles en la app del inversor y si el instalador aceptaría pagar una tarifa recurrente mensual por panel para mantener el servicio activo.

#### Lean UX Canvas

El Lean UX Canvas sintetiza los principales elementos del modelo de aprendizaje de SolarPulse IoT y relaciona el problema de negocio con los usuarios, resultados, supuestos, soluciones e hipótesis que serán evaluadas.

> **Artefacto:** Lean UX Canvas

<p align="center">
  <img src="assets/Chapter-1/Lean_Ux_Canvas.png" alt="Lean UX Canvas de SolarPulse IoT" width="800px">
</p>

---

## 1.3. Segmentos objetivo

SolarPulse IoT diferencia entre los **usuarios directos** que interactúan directamente con el sistema gestionando o controlando los paneles solares y el **cliente institucional** son los que necesitan mayor gestion y control del sistema porque propociones mucho mas grande como son las empresas o sectores poco transitados.

Los tres segmentos principales de usuarios definidos para la investigación son los **Gestores de Activos Comerciales e Industriales Ligeros**, las **Familias Residenciales con Sistemas Solares Activos** y **Hogares en Transición Energética**. Como cliente institucional se consideran [FALTA CONTEXTO DE APOYO].

---

#### Segmento Objetivo #1: Gestores de Activos Comerciales e Industriales Ligeros (Pymes de Alto Consumo)

Perfil y Cobertura Geográfica: Gerentes de operaciones, administradores de finanzas o dueños de pymes en Lima Metropolitana (talleres de manufactura en Ate o San Juan de Lurigancho, centros logísticos en Huachipa, colegios privados, clínicas y almacenes refrigerados). Operan con contratos comerciales o residenciales de alta demanda (tarifas reguladas tipo BT5B/BT5A de Luz del Sur o Pluz Energía).

Contexto Operativo: Cuentan con arreglos fotovoltaicos de mediana escala (10 kW a 50+ kW) instalados por integradores locales (como Novum Solar o SolarTech Perú). Su modelo económico depende 100% del autoconsumo inmediato en horario diurno para reducir la compra de energía a la red distribuidora.

##### Puntos de Dolor (Pain Points): 

Falta de sincronización entre los picos de consumo de sus maquinarias y las ventanas horarias de máxima irradiación solar.
Inexistencia de reportes financieros automatizados en moneda local (Soles) que demuestren a gerencia el ahorro real frente a la facturación de la red.

Miedo a paradas no planificadas de inversores o bancos de paneles que deriven en sobrecostos imprevistos de electricidad comercial.
Propuesta de Valor / Beneficio Buscado: Certeza financiera del retorno de inversión (ROI), balance neto de energía en tiempo real y detección inmediata de ineficiencias operativas antes del cierre mensual de facturación.

##### Requerimientos Mandatorios para la Base de Datos:

Instalaciones: Atributos para la tarifa eléctrica local contratada (moneda, costo unitario por kWh en soles, distribuidora y potencia contratada).

Consumos vs. Mediciones: Indexación temporal estricta por intervalos horarios (15-60 min) para contrastar demanda de carga vs. generación y calcular el porcentaje de autoconsumo e inyección/desperdicio.
Fallas: Categorización técnica de incidencias críticas que impacten strings completos de paneles, con registro de pérdidas económicas estimadas en soles durante el tiempo de inactividad.


#### Segmento Objetivo #2: Familias Residenciales con Sistemas Solares Activos (Propietarios Urbanos y Campestres)

Perfil y Cobertura Geográfica: Propietarios de viviendas residenciales unifamiliares en distritos con alta radiación o casas de campo/playa de Lima (La Molina, Cieneguilla, Chosica, Pachacámac, Lurín y balnearios del sur de Lima). Cuentan con instalaciones de autoconsumo de 3 kW a 10 kW (de 6 a 24 paneles).

Contexto Operativo: Adquirieron sus kits solares llave en mano mediante empresas instaladoras residenciales (como Waira Energía o Ecovoltaica). Se enfrentan al clima particular de la costa de Lima: alta humedad y acumulación constante de polvo/hollín urbano, lo que produce degradación silenciosa (soiling).

##### Puntos de Dolor (Pain Points):

- "Abandono posventa": el instalador original entrega una aplicación en inglés llena de variables eléctricas abstractas (amperios, voltios) que la familia no comprende ni revisa.
- Incertidumbre estacional: desconocen si una baja producción se debe a la nubosidad habitual de Lima o a suciedad/avería física en un panel específico.
- Falta de una red confiable y accesible de técnicos para servicios de limpieza y mantenimiento correctivo.

Propuesta de Valor / Beneficio Buscado: Tranquilidad de que el techo solar funciona de forma óptima, visualización de métricas en soles ahorrados y alertas preventivas simples que indican cuándo conviene limpiar o revisar un panel puntual.

##### Requerimientos Mandatorios para la Base de Datos:mediciones: 

- Algoritmo de normalización que traduzca la potencia instantánea a métricas comprensibles para el usuario final (ahorro acumulado en soles y porcentaje de autosuficiencia energética).
- Fallas: Campo de descripción en lenguaje natural no técnico (ej. "Panel 4: Se detecta reducción de corriente compatible con acumulación de polvo o sombra").
- Mantenimientos y técnicos: Trazabilidad de órdenes de servicio para documentar limpiezas de paneles, revisiones de cableado, costo del servicio y calificación del técnico.

#### Segmento Objetivo 3: Hogares en Transición Energética (Compradores y Evaluadores Potenciales)

Perfil y Cobertura Geográfica: Jefes de hogar y familias de sectores socioeconómicos B y C+ de Lima con vivienda propia, conscientes del impacto ambiental o frustrados por los incrementos continuos en los recibos de luz. Evalúan activamente pasarse a la energía solar o compran kits básicos en cadenas de mejoramiento del hogar (Promart, Sodimac) y distribuidores eléctricos locales.

Contexto Operativo: Tienen la intención de compra pero están paralizados en la fase de decisión por falta de información transparente, miedo a sobrecostos de instalación y desconfianza técnica hacia proveedores informales.

##### Puntos de Dolor (Pain Points):

- Inseguridad sobre la rentabilidad real de la tecnología solar en el microclima de su distrito (ej. creen erróneamente que en Lima "no sale a cuenta" por los inviernos nublados).
- Dificultad para saber cuántos paneles realmente necesitan según sus electrodomésticos y hábitos de consumo diario.
- Ausencia de métricas tangibles de sostenibilidad que validen el aporte ambiental de su inversión.

Propuesta de Valor / Beneficio Buscado: Certeza y acompañamiento técnico antes de comprar. Poder ingresar sus consumos históricos para recibir un dimensionamiento fidedigno basado en datos reales de instalaciones vecinas, con proyección de ahorro y métricas ambientales claras.

##### Requerimientos Mandatorios para la Base de Datos:

- Consumos: Capacidad de registrar patrones de consumo típicos de viviendas (curvas de carga históricas) para ejecutar simulaciones de dimensionamiento.
- Paneles: Catálogo normalizado de especificaciones de hardware comercial (marca, modelo, potencia nominal de fábrica y coeficientes de degradación térmica) para contrastar alternativas del mercado.
- Instalaciones: Parámetros de factores de emisión locales ($kgCO_2/kWh$) para calcular equivalencias tangibles (árboles equivalentes plantados y emisiones evitadas) como factor motivacional de adopción.


<div style="page-break-before: always;"></div>


# CAPÍTULO II: RECOPILACIÓN Y ANÁLISIS DE REQUISITOS

## 2.1. Entrevistas

### 2.1.1 Diseño de entrevistas

#### Segmento Objetivo 1: Gestores de Activos Comerciales e Industriales Ligeros (Pymes)

#### Descripción del segmento

Gerentes de operaciones, administradores o dueños de pymes en Lima Metropolitana o provincias con instalaciones solares de mediana escala (10 kW a 50+ kW) bajo tarifas comerciales reguladas. Requieren trazabilidad estricta del autoconsumo frente a la red eléctrica y detección inmediata de fallas para evitar sobrecostos operativos.

--- 

#### Batería de preguntas

#### Perfil Demográfico y Background:

- ¿Cuál es su cargo actual, edad, profesión y en qué distrito opera la sede o planta de su empresa?
- ¿Cuál es el giro comercial de la empresa y cómo está estructurado su equipo operativo o de mantenimiento?
- ¿Podría detallar su trayectoria en la administración de estas instalaciones y cuántos años lleva operando con energía solar en su negocio?

#### Personalidad, Marcas e Influencias:

- ¿Cómo definiría su estilo de gestión respecto al control de costos y la continuidad operativa (ej. preventivo, analítico, reactivo a reportes)?
- ¿Qué marcas de equipamiento solar (inversores, paneles) o referentes del sector energético utiliza o toma como estándar de confianza?
- ¿Qué plataformas de software de gestión industrial, monitoreo de energía o ERP utiliza habitualmente en su día a día? 

#### Tecnología, Dispositivos y Canales (Habilidades):

- ¿A través de qué dispositivos (laptop corporativa, PC de escritorio, smartphone) consulta con mayor frecuencia las operaciones y consumos del negocio?
- ¿Qué canales digitales emplea internamente para coordinar órdenes de trabajo y reparaciones con técnicos o cuadrillas de campo?
- Del 1 al 10, ¿qué tan cómodo se siente su equipo al adoptar plataformas en la nube o herramientas de telemetría IoT?
#### Extracción de Requisitos para la Base de Datos (Pain Points, Entidades y Atributos):

- Entidad Instalacion y Tarifa: ¿Qué datos exactos de su recibo eléctrico (tipo de tarifa ej. BT5A/BT5B, potencia contratada, distribuidora, costo unitario por kWh en Soles) necesita asociar a su instalación para auditar el ahorro real?
- Entidades Medicion y Consumo: ¿Con qué periodicidad o intervalos horarios (ej. cada 15 min, horario punta/fuera de punta) requiere cruzar la generación solar frente a la demanda de su maquinaria para evitar desperdicio energético?
- Entidades Incidencia, Alerta y Anomalia: Cuando ocurre una caída de tensión o fallo en un string completo, ¿qué información mínima necesita que guarde el sistema (panel afectado, pérdida económica estimada en Soles por hora, fecha/hora exacta)?
- Entidades Mantenimiento, Tecnico, Repuesto y Costo: Al contratar una reparación o mantenimiento, ¿qué registros exige documentar (técnico responsable, horas de trabajo, repuestos sustituidos, número de orden y costo total)?

#### Segmento Objetivo 2: Familias Residenciales con Sistemas Solares Activos

#### Descripción del segmento

Propietarios de viviendas unifamiliares en distritos con alta radiación o casas de playa/campo de Lima con kits solares de 3 kW a 10 kW. Se enfrentan a la acumulación de suciedad y polvo (soiling) y requieren monitoreo sencillo, traducción de métricas técnicas a dinero y coordinación confiable de mantenimiento.

---

#### Batería de preguntas

#### Perfil Demográfico y Background:

- ¿Podría indicarme su edad, distrito de residencia habitual y ocupación?   ¿Cómo está conformado su hogar y qué tipo de vivienda tiene (casa urbana, casa de campo, casa de playa)?
- ¿Cuánto tiempo lleva con su sistema solar instalado y cuántos paneles componen aproximadamente su techo fotovoltaico?

#### Personalidad, Marcas e Influencias:

- ¿Cómo se describiría al momento de cuidar la economía y el mantenimiento de su hogar (ej. meticuloso, práctico, desinteresado hasta que algo falla)?
- ¿Qué marcas de tecnología para el hogar o instaladores solares locales le generan mayor confianza y reputación?
- ¿Qué aplicaciones de servicios públicos (banca, app de luz de Enel/Luz del Sur) consulta con regularidad?

#### Tecnología, Dispositivos y Canales (Habilidades):

- ¿En qué dispositivo prefiere revisar el estado de su vivienda: smartphone personal, tablet o computadora familiar?
- ¿Qué canales digitales utiliza para comunicarse con el servicio técnico o proveedores de servicios del hogar (WhatsApp, llamadas, formularios web)?
- Del 1 al 10, ¿qué tan comprensible le resulta la interfaz de la aplicación actual que le entregó la empresa instaladora? 

#### Extracción de Requisitos para la Base de Datos (Pain Points, Entidades y Atributos):

- Entidades Medicion y Ahorro: En lugar de kilovatios o amperios, ¿qué campos comprensibles necesita ver registrados en su historial (soles ahorrados al mes, porcentaje de energía propia consumida, CO2 evitado)?
- Entidades Alerta y Anomalia: Si un panel baja su producción por polvo, suciedad o sombra, ¿qué descripción en lenguaje no técnico espera que guarde la alerta (ej. mensaje descriptivo, nivel de severidad, recomendación de limpieza)?
- Entidades Mantenimiento y Tecnico: Al solicitar un servicio de limpieza de paneles, ¿qué datos del técnico y de la visita le resulta indispensable registrar para su seguridad (nombre, empresa instaladora, calificación/reseñas, fecha y costo del servicio)?   

#### Segmento Objetivo 3: Hogares en Transición Energética (Compradores Potenciales)

#### Descripción del segmento

Jefes de hogar de Lima interesados en migrar a energía solar para reducir sus recibos de luz, pero detenidos por la falta de transparencia en costos, dimensionamiento y rentabilidad real en su distrito.

--- 

#### Batería de preguntas

#### Perfil Demográfico y Background:

- ¿Cuál es su edad, distrito de residencia y número de miembros que habitan en la vivienda?
- ¿Qué tipo de propiedad tiene (casa propia, departamento, casa campestre) y qué área de techo dispone aproximadamente?
- ¿Cuál es el promedio mensual que paga en su recibo de electricidad actualmente?

#### Personalidad, Marcas e Influencias:

- ¿Qué factores pesan más en su proceso de compra de tecnología para el hogar: el ahorro económico, la sostenibilidad ambiental o la reputación de la marca?
- ¿En qué tiendas o canales suele buscar referencias de equipamiento para el hogar (Promart, Sodimac, distribuidores técnicos, recomendaciones de conocidos)?
- Tecnología, Dispositivos y Canales (Habilidades):
¿Qué dispositivos utiliza prioritariamente cuando investiga productos de alto valor antes de comprarlos?
- ¿Qué medios digitales prefiere utilizar para recibir cotizaciones o diagnósticos técnicos (WhatsApp, correo electrónico, cotizadores interactivos en web)?
- Del 1 al 10, ¿qué tan dispuesto está a utilizar un simulador digital interactivo para calcular su consumo de energía?

#### Extracción de Requisitos para la Base de Datos (Pain Points, Entidades y Atributos):

- Entidades Consumo_Historico y Simulacion: Para calcular cuántos paneles necesita, ¿qué variables de su consumo estaría dispuesto a registrar (consumo en kWh de los últimos meses, inventario de electrodomésticos de alto consumo, horarios de permanencia en casa)?
- Entidad Catalogo_Panel: Al evaluar modelos de paneles en un catálogo, ¿qué atributos técnicos considera indispensables para comparar opciones (marca, potencia nominal en Watts, años de garantía, costo unitario, eficiencia de degradación)?
- Entidades Factor_Emision y Presupuesto: ¿Qué indicadores de impacto ambiental desearía ver reflejados en el cálculo final (árboles equivalentes, reducción estimada de huella de carbono, tiempo estimado de retorno de inversión en meses/años)?

### 2.1.2 Registro de entrevistas

Las entrevistas fueron registradas en video y se organizaron según el segmento objetivo correspondiente. Cada registro incluye información básica del entrevistado, captura del video, enlace, timing, duración y un resumen descriptivo de sus respuestas, prestando especial atención a sus hábitos tecnológicos y pain points.

**Enlace del video consolidado de entrevistas:** [Entrevistas juntas](https://upcedupe-my.sharepoint.com/personal/u20211a574_upc_edu_pe/_layouts/15/stream.aspx?id=%2Fpersonal%2Fu20211a574_upc_edu_pe%2FDocuments%2Fupc-pre-202610-1asi0787-15869-Heliosync_Technologie-needfinding-TP1%2Emp4&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0=&ga=1)

##### Segmento Objetivo 1: Gestores de Activos Comerciales e Industriales Ligeros (Pymes)

**Entrevista 1 - Elias Coronel**
*   **Edad:** 26 años
*   **Distrito:** San Borja
*   **Ocupación:** Ingeniero Industrial
*   **Inicio en el video (Timing):** 0:01
*   **Duración:** 6:13 minutos
*   **Link de Video:** [Entrevista](https://youtu.be/FVRP54Lk8DQ)
*   **Screenshot:**
  ![Ruta_screenshot_entrevista_1](assets/Chapter-2/Interview%20segment%201.png)
*   **Resumen descriptivo:** Elias comentó que es administrador de operaciones en una fábrica en Villa el Salvador, donde gestiona el mantenimiento con técnicos internos y externos. Mencionó que, con tres años de experiencia en energía solar, aplica un enfoque preventivo y analítico para controlar costos y evitar paradas en la producción. Explicó que priorizan equipos solares confiables y con buen soporte, gestionando la información mediante un ERP y Excel desde su laptop corporativa o celular. Señaló que su equipo se adapta bien a la tecnología, coordinando sus labores diarias de forma práctica por WhatsApp y correo. Reconoció que para auditar el impacto de los paneles necesita un historial detallado del consumo y tarifas, medido idealmente en intervalos de 15 minutos para ser preciso. También admitió que, ante cualquier falla, es vital que el sistema registre automáticamente el equipo afectado, el tiempo inactivo y la pérdida económica. Finalmente, indicó que toda intervención técnica debe quedar estrictamente documentada, detallando el responsable, los repuestos usados, las horas invertidas y el costo total de la reparación.


##### Segmento Objetivo 2: Familias Residenciales con Sistemas Solares Activos

**Entrevista 1 - Adriana Salazar**
*   **Edad:** 24 años
*   **Distrito:** La Molina
*   **Ocupación:** Ingeniera Civil
*   **Inicio en el video (Timing):** 0:00
*   **Duración:** 5:08
*   **Link de Video:** [Entrevista](https://youtu.be/lwn3OLEs3s8)
*   **Screenshot:**
  ![Ruta_screenshot_entrevista_1](assets/Chapter-2/Interview%20segment%202.png)
*   **Resumen descriptivo:** La ingeniera Salazar comentó que tiene 24 años y vive con su familia en La Molina. Mencionó que, con su perfil de ingeniería civil, mantiene un enfoque práctico y minucioso para controlar el mantenimiento de su hogar, buscando resolver problemas de forma rápida. Explicó que cuenta con 12 paneles solares instalados desde hace dos años y que, al elegir, se inclina por marcas reconocidas con buenas reseñas. Señaló que gestiona los servicios de su hogar utilizando las apps del banco y de la compañía eléctrica, y que, para el sistema solar, prefiere la comodidad de su smartphone para revisar su historial. Reconoció que, para coordinar servicios técnicos, WhatsApp es su principal canal por la facilidad de enviar imágenes o videos de forma rápida. También admitió que la aplicación de sus paneles solares es relativamente sencilla, pero que algunos de sus datos técnicos pueden resultar difíciles de interpretar. Finalmente, indicó que para llevar un buen registro de los paneles, le interesa conocer su ahorro en soles, el porcentaje de energía que utiliza de los mismos y que, si estos fallan, le gustaría recibir un mensaje sencillo y detallar la gravedad del problema.


##### Segmento Objetivo 3: Hogares en Transición Energética (Compradores Potenciales)

**Entrevista 1 - Katia Chilo Vargas**
*   **Edad:** 28 años
*   **Distrito:** San Juan de Lurigancho
*   **Ocupación:** Ingeniera Civil
*   **Inicio en el video (Timing):** 0:01
*   **Duración:** 5:59
*   **Link de Video:** [Entrevista](https://youtu.be/adLwAlIbEf0)
*   **Screenshot:**
  ![Ruta_screenshot_entrevista_1](assets/Chapter-2/Interview%20segment%203.png)
*   **Resumen descriptivo:** Katia comentó que tiene 28 años y vive con su familia de cuatro miembros en una casa en San Juan de Lurigancho, disponiendo de espacio en el techo para una posible instalación. Mencionó que su prioridad al buscar tecnología solar es el ahorro económico frente a su recibo mensual (de 180 a 250 soles) y conocer el tiempo de retorno de inversión. Explicó que busca marcas reconocidas que ofrezcan eficiencia, garantía y larga vida útil, investigando opciones desde su celular pero revisando presupuestos formales en su laptop. Señaló que prefiere WhatsApp para comunicaciones rápidas, dejando el correo electrónico para documentos detallados. Reconoció una alta disposición para usar un simulador digital donde pueda ingresar su consumo en kilovatios, el uso de sus electrodomésticos y los miembros del hogar, para así calcular la cantidad de paneles necesarios y su ahorro real. Finalmente, indicó que, además del impacto financiero, le interesa ver reflejada la reducción de su huella de carbono como un beneficio adicional.


### 2.1.3 Análisis de entrevistas

El análisis de entrevistas permite identificar patrones recurrentes, características objetivas, características subjetivas, necesidades operativas y oportunidades de mejora relacionadas con el dominio tecnologico de SolarPulse IoT.

##### Resumen de entrevistas analizadas

| Segmento | Entrevistas analizadas | Cantidad |
| :--- | :--- | :--- |
| Gestores de Activos Comerciales e Industriales Ligeros | Elias Coronel | 1 |
| Familias Residenciales con Sistemas Solares Activos | Adriana Salazar | 1 |
| Hogares en Transición Energética | Katia Chilo Vargas | 1 |
| **Total** | — | **3** |

##### Segmento Objetivo 1: Gestores de Activos Comerciales e Industriales Ligeros

###### Análisis de características objetivas

| Característica objetiva | Evidencia identificada | Porcentaje |
| :--- | :--- | :--- |
| Gestión preventiva y analítica | El 100% de los gestores entrevistados indicó que mantiene un enfoque preventivo y analítico para detectar fallas tempranamente, evitar paradas en la producción y reducir el impacto económico de la operación. | 100 % |
| Monitoreo operativo con herramientas digitales y móviles | El 100% señaló utilizar ERP, Excel, laptops corporativas y smartphones para supervisar la operación, mostrando alta adaptabilidad a entornos en la nube y herramientas multiplataforma. | 100 % |
| Registro detallado del consumo energético | El 100% requirió mantener historiales de consumo en intervalos de 15 minutos para auditar el ahorro real, relacionando datos de tarifas, potencia contratada y horarios de operación. | 100 % |
| Identificación automática de fallas y pérdida económica | El 100% manifestó que es indispensable que el sistema detecte automáticamente el equipo afectado, el tiempo de inactividad y estime la pérdida económica en soles. | 100 % |
| Trazabilidad de mantenimientos externos | El 100% exige documentar el nombre del técnico, horas de trabajo, repuestos utilizados y costo total del mantenimiento para evaluar la ejecución de servicios externos. | 100 % |

###### Análisis de características subjetivas

| Característica subjetiva | Evidencia identificada | Porcentaje |
| :--- | :--- | :--- |
| Prioridad por la continuidad operativa | Los entrevistados expresaron preocupación por evitar interrupciones en la producción, considerando la detección temprana de fallas como una estrategia clave para proteger la continuidad del negocio. | 100 % |
| Preferencia por soluciones intuitivas y flexibles | Los gestores valoran la combinación de herramientas digitales y dispositivos móviles, ya que les permite monitorear el sistema desde distintos contextos y mantener la operación bajo control sin dependencia de un solo canal. | 100 % |
| Importancia del control financiero y la evidencia | Se percibe una fuerte necesidad de validar el ahorro real mediante datos históricos y medidos con precisión, dado que la inversión en energía solar se evalúa desde la rentabilidad y la trazabilidad de los costos. | 100 % |
| Sensación de seguridad ante incidentes técnicos | Los participantes muestran una alta expectativa respecto a la automatización del diagnóstico, ya que consideran que un sistema que identifique fallas y cuantifique pérdidas aporta mayor confianza y agilidad en la toma de decisiones. | 100 % |
| Necesidad de transparencia y responsabilidad en mantenimientos | Los entrevistados consideran que la documentación detallada de cada servicio externo es esencial para garantizar calidad, controlar costos y evaluar la responsabilidad de terceros. | 100 % |

**Interpretación del segmento:**  
Los gestores de activos comerciales e industriales ligeros muestran una visión altamente operacional y orientada a la continuidad de la producción. Su principal preocupación no es solo el rendimiento energético, sino la capacidad de detectar fallas con anticipación, medir con precisión el consumo y mantener evidencia sólida sobre costos y mantenimientos. Además, valoran herramientas digitales accesibles y móviles, así como sistemas automatizados que les permitan tomar decisiones con mayor rapidez, confianza y respaldo documental. Esto evidencia una necesidad clara de soluciones tecnológicas que integren monitoreo, trazabilidad, análisis predictivo y control económico.

##### Segmento Objetivo 2: Familias Residenciales con Sistemas Solares Activos

###### Análisis de características objetivas

| Característica objetiva | Evidencia identificada | Porcentaje |
| :--- | :--- | :--- |
| Perfil práctico y cuidadoso con la economía del hoga | El 100% de los usuarios residenciales manifestó priorizar la prevención y la resolución temprana para evitar que los costos de reparación aumenten. | 100 % |
| Uso predominante del smartphone en la gestión diaria | El 100% indicó que usa principalmente el smartphone para revisar el estado de su vivienda, aprovechando aplicaciones bancarias y de servicios básicos por su rapidez y accesibilidad. | 100 % |
| Dificultad de comprensión de datos técnicos | El 100% señaló que las interfaces actuales de los sistemas solares presentan información demasiado técnica, por lo que requieren métricas más comprensibles y fácilmente interpretables. | 100 % |
| Necesidad de alertas simples y accionables | El 100% prefirió recibir notificaciones en un lenguaje sencillo, con recomendaciones claras sobre el problema y su nivel de gravedad, como si un panel requiere limpieza por polvo. | 100 % |
| Importancia del historial y la trazabilidad de mantenimientos | El 100% consideró esencial registrar información sobre visitas, técnicos responsables y costos de reparación para fortalecer la confianza y garantizar la seguridad del sistema. | 100 % |

###### Análisis de características subjetivas

| Característica subjetiva | Evidencia identificada | Porcentaje |
| :--- | :--- | :--- |
| Sensación de control y tranquilidad económica | Los usuarios muestran una preocupación constante por manejar eficientemente sus gastos del hogar, buscando prevenir fallas antes de que se vuelvan costosas. | 100 % |
| Preferencia por soluciones rápidas y accesibles | La movilidad y la facilidad de uso del smartphone se perciben como un factor clave para monitorear el sistema solar sin complicaciones ni dependencia de equipos más complejos. | 100 % |
| Frustración frente a la complejidad técnica | Los participantes expresan incomodidad al interpretar datos técnicos en las aplicaciones, lo que sugiere que una interfaz más amigable influye directamente en la experiencia de uso. | 100 % |
| Necesidad de confianza y claridad en la comunicación | Los usuarios desean alertas comprensibles, con mensajes directos y orientados a la acción, ya que esto reduce la incertidumbre y mejora la toma de decisiones. | 100 % |
| Apreciación por la trazabilidad y la reputación | La referencia de proveedores y el registro histórico de intervenciones son percibidos como elementos clave para sentirse seguros y respaldados en la gestión de su instalación solar. | 100 % |

**Interpretación del segmento:**  
El segmento de familias residenciales con sistemas solares activos se caracteriza por una adopción tecnológica práctica, enfocada en la comodidad, la seguridad financiera y la claridad operativa. A pesar de contar con instalaciones solares, los usuarios evidencian dificultades con la complejidad de la información presentada por las aplicaciones, lo que limita su capacidad de comprender el rendimiento real del sistema. Esto sugiere una necesidad clara de interfaces más amigables, alertas comprensibles y registros detallados que apoyen la toma de decisiones sin generar ansiedad ni confusión. En consecuencia, la solución ideal para este segmento debe priorizar simplicidad, accesibilidad y confianza, integrando información útil para el hogar en un formato claro y accionable.

##### Segmento Objetivo 3: Hogares en Transición Energética (Compradores Potenciales)

###### Análisis de características objetivas

| Característica objetiva | Evidencia identificada | Porcentaje |
| :--- | :--- | :--- |
| Motivación principal por ahorro económico | El 100% de los compradores potenciales indicó que su principal motivación para adquirir tecnología solar es reducir el gasto recurrente de su recibo de electricidad y conocer el tiempo exacto de retorno de inversión. | 100 % |
| Priorización de marcas confiables y equipos eficientes | El 100% señaló que evalúa la reputación de la marca, la eficiencia de los equipos, las garantías y la vida útil prolongada como criterios clave para elegir una solución solar confiable. | 100 % |
| Disposición a utilizar simuladores personalizados | El 100% mostró alta disposición para emplear simuladores interactivos que permitan ingresar variables como consumo histórico en kWh, electrodomésticos con mayor consumo y número de residentes del hogar. | 100 % |
| Uso combinado de smartphone y laptop según la etapa de compra | El 100% indicó que usa principalmente el smartphone y WhatsApp para consultas rápidas y contacto técnico, mientras que la laptop y el correo electrónico se reservan para cotizaciones y documentos formales. | 100 % |
| Interés por indicadores ambientales además del ahorro financiero | El 100% consideró valioso que el sistema muestre, además de la proyección económica, el impacto ambiental generado por la reducción de la huella de carbono. | 100 % |

###### Análisis de características subjetivas

| Característica subjetiva | Evidencia identificada | Porcentaje |
| :--- | :--- | :--- |
| Necesidad de seguridad financiera y previsibilidad | Los entrevistados expresan una fuerte preocupación por conocer cuánto ahorrarán y en qué plazo recuperarán la inversión, buscando tranquilidad y control sobre sus gastos del hogar. | 100 % |
| Confianza en soluciones probadas y con respaldo | La preferencia por marcas reconocidas y garantías largas refleja una búsqueda de estabilidad, minimización de riesgos y evitación de fallas frecuentes. | 100 % |
| Curiosidad por la personalización tecnológica | Los compradores potenciales muestran apertura a herramientas digitales interactivas que les permitan adaptar la propuesta a su consumo real y a la estructura de su hogar. | 100 % |
| Preferencia por canales ágiles y sencillos de comunicación | El uso de WhatsApp y smartphone se percibe como una forma práctica y eficiente de obtener información rápida, sin necesidad de procesos más complejos en las primeras etapas de decisión. | 100 % |
| Valoración del impacto social y ambiental | Además del ahorro económico, los participantes consideran importante visualizar la reducción de la huella de carbono como un beneficio complementario que refuerza la decisión de adopción. | 100 % |

**Interpretación del segmento:**  
El segmento de hogares en transición energética está conformado por usuarios que aún no han adoptado la tecnología solar de manera definitiva, pero muestran un alto interés en hacerlo cuando puedan verificar claramente sus beneficios económicos y operativos. Su decisión de compra está fuertemente influenciada por la capacidad de calcular con precisión el ahorro esperado, el tiempo de retorno de la inversión y la confiabilidad de los equipos. Además, la preferencia por herramientas digitales sencillas y personalizadas evidencia una apertura a soluciones tecnológicas que faciliten la comparación de opciones, la planificación y la toma de decisiones. Este grupo valora no solo la reducción de costos, sino también la sostenibilidad ambiental, lo que sugiere que una propuesta comercial integral debe combinar rentabilidad, confianza y claridad visual en sus beneficios.


##### Conclusiones generales del análisis

* El ahorro económico es el motivador principal y transversal en el 100% de la muestra, siendo el indicador más importante tanto para reducir el gasto familiar mensual como para optimizar los costos operativos en las empresas.
* Existe una preferencia unánime por el uso de WhatsApp como canal principal para comunicaciones rápidas, reportes de fallas y asistencia técnica, debido a su inmediatez y facilidad para compartir evidencia visual. En contraste, el correo electrónico y el uso de laptops se reservan estrictamente para tareas más formales, como la revisión de presupuestos y reportes detallados.
* Se identificó una clara necesidad de traducir los datos técnicos a un lenguaje financiero y sencillo. Los usuarios residenciales (actuales y potenciales) demandan ver su consumo directamente en “soles ahorrados” y conocer el tiempo de retorno de su inversión, mientras que el sector industrial requiere visualizar las pérdidas económicas ante fallas, respaldadas con datos técnicos granulares.
* La confianza, la reputación y la transparencia son factores críticos a lo largo de todo el ciclo de vida del producto. Los usuarios de hogares se guían fuertemente por el prestigio de la marca, las garantías y las reseñas de otros clientes, mientras que a nivel corporativo esta confianza se traduce en exigir un registro documentado y estricto de cada intervención técnica.
* Se valida la oportunidad de desarrollar una plataforma digital versátil: que cuente con simuladores intuitivos, métricas de ahorro y datos de impacto ambiental (huella de carbono) para captar y fidelizar clientes residenciales, y que a su vez ofrezca módulos robustos de auditoría y gestión de mantenimiento preventivo para el sector empresarial.


## 2.2. Requisitos

#### Requisitos funcionales

| Código | Descripción | Entidad Directa Relacionada |
| ------ | -------     | ------    |
| US-01  | Registrar y gestionar los usuarios de la plataforma de acuerdo con su rol. | Usuario, Rol |
| US-02 | Registrar y gestionar las instalaciones fotovoltaicas. | Instalación |
| US-03 | Registrar los paneles solares asociados a una instalación fotovoltaica. | Panel Solar |
| US-04 | Registrar sensores IoT asociados a los paneles solares. | Sensor IoT |
| US-05 | Registrar las mediciones obtenidas por los sensores (Voltaje, corriente, temperatura). | Medición |
| US-06 | Identificar posibles anomalías a partir de las mediciones registradas. | Anomalía |
| US-07 | Identificar posibles anomalías a partir de las mediciones registradas. | Anomalía |
| US-08 | Generar alertas cuando se detecten condiciones anormales en paneles o instalaciones. | Alerta |
| US-09 | Registrar y gestionar las incidencias detectadas en paneles solares | Incidencia |
| US-10 | Generar órdenes de mantenimiento asociadas a una incidencia. | Orden de mantenimiento |
| US-11 |Asignar órdenes de mantenimiento a técnicos responsables. | Orden de mantenimiento, Técnico |
| US-12 | Registrar las actividades realizadas durante una intervención de mantenimiento. | Activador de mantenimiento |
| US-13 | Registrar los repuestos utilizados durante la actividad de mantenimiento | Repuesto, Detalle de presupuesto |
| US-14 | Registrar los costos relacionados con actividades de mantenimiento y repuestos utilizados. | Costo mantenimiento |
| US-15 | Consultar el historial de mantenimientos realizados sobre una instalación o panel. | Instalación, Panel Solar, Orden de mantenimiento, Activador de mantenimiento |


#### Requisitos No funcionales

| Código | Descripción | Propósito |
| ------ | ----------- | --------- |
| RNF-1 | Validar credenciales y permisos por rol en un tiempo máximo de 1.5 segundos, bloqueando el acceso al tercer intento fallido continuo  | Seguridad |
| RNF-2 | Ejecutar validaciones de integridad referencial y comprobación de esquemas en menos de 2 segundos por cada lote de mediciones entrantes. |  Integridad  |
| RNF-3 | Ingerir y persistir de manera continua más de 1,000 registros por segundo de telemetría sin degradar el rendimiento de lectura. | Escalabilidad |
| RNF-4 | Admitir un incremento anual del 100% en el volumen de almacenamiento de lecturas históricas manteniendo tiempos de consulta estables mediante particionamiento temporal. | Escalabilidad |
| RNF-5 | Retornar métricas analíticas agregadas (por día, mes o año) en menos de 3 segundos para tableros de control con más de 100 paneles. | Rendimiento |
| RNF-6 | Transformar y registrar cargas de telemetría de sensores IoT multimarca en menos de 5 segundos por trama entrante. | Interoperabilidad |
| RNF-7 | Recuperar la base de datos a su último estado consistente en un lapso máximo de 2 horas (RTO) ante fallos críticos del sistema gestor. | Recuperabilidad |
| RNF-8 | Mantener la operatividad de los servicios de lectura y persistencia durante al menos el 99.5% del tiempo anual. | Disponibilidad |
| RNF-9 | Registrar y enlazar automáticamente el identificador de la anomalía, la alerta y la incidencia técnica generada en no más de 2 segundos. | Trazabilidad |
| RNF-10 | Documentar en la base de datos el historial secuencial de intervenciones (orden de trabajo, técnico asignado, tareas y repuestos utilizados) en un tiempo menor a 3 segundos por evento. | Trazabilidad |

<div style="page-break-before: always;"></div>


# CAPÍTULO III: DISEÑO DE BASE DE DATOS
## 3.1. Entidades

Realizamos el diseño de entidades para armas nuestras tablas necesarias y comenzar nuestro diagrama según los datos obtenidos de nuestros usuarios entrevistas y adaptando algunas tablas fundamentales que son pertinentes para el sistema.

| Usuario | Es necesaria para identificar a las personas que utilizan la plataforma y gestionar su acceso según el rol que desempeñen dentro de SolarPulse IoT. |
| :---- | :---- |
| Rol | Es importante para diferenciar los tipos de usuarios y controlar el acceso a la información y funcionalidades de acuerdo con los permisos asignados. |
| Instalación | Es fundamental porque representa el sistema fotovoltaico que será monitoreado por la plataforma. Permite centralizar la información relacionada con cada instalación solar. |
| Panel Solar | Es necesaria para identificar y controlar individualmente cada panel de una instalación, permitiendo detectar problemas específicos y conocer su rendimiento. |
| Sensor IoT | Es fundamental para obtener los datos provenientes de los paneles solares, permitiendo realizar el monitoreo de variables como voltaje, corriente y temperatura. |
| Medición | Es necesaria para almacenar los datos obtenidos por los sensores a lo largo del tiempo y permitir el análisis del comportamiento de los paneles. |
| Anomalía | Permite registrar las condiciones anormales detectadas a partir de las mediciones, facilitando la identificación temprana de posibles problemas. |
| Alerta | Es necesaria para comunicar oportunamente al usuario la detección de una condición anómala en un panel o instalación. |
| Incidencia | Permite registrar y realizar seguimiento a los problemas detectados que requieren una intervención o solución técnica. |
| Orden mantenimiento | Es necesaria para organizar y gestionar las actividades que deben realizarse para solucionar una incidencia detectada. |
| Tecnico | Permite identificar al responsable de realizar las intervenciones de mantenimiento y mantener trazabilidad sobre quién ejecutó cada trabajo. |
| Actividad mantenimiento | Es necesaria para registrar las acciones realizadas durante una intervención y conservar el historial de mantenimiento de la instalación o panel. |
| Repuesto | Permite controlar los componentes utilizados durante las actividades de mantenimiento y llevar un registro de los recursos empleados. |
| Detalle presupuesto | Es necesario registrar específicamente los repuestos utilizados en cada actividad de mantenimiento y relacionarlos con el trabajo realizado. |
| Cliente | Es necesaria para representar a las personas naturales o jurídicas propietarias de las instalaciones fotovoltaicas y gestionar su información fiscal y de contacto. |
| Costo mantenimiento | Permite registrar y controlar los costos asociados a las actividades de mantenimiento y a los repuestos utilizados, facilitando la trazabilidad económica. |

## 3.2. Atributos

Los atributos definidos a continuación no han sido concebidos de manera aislada, sino que emergen del análisis exhaustivo y la síntesis de las necesidades detectadas en las entrevistas aplicadas a cada uno de nuestros segmentos objetivo (gestores comerciales, familias residenciales y evaluadores en transición energética). Cada campo ha sido rigurosamente seleccionado para responder a dolores específicos expresados por los usuarios “como la necesidad de auditar ahorros en soles, interpretar alertas en lenguaje no técnico, trazar costos de mantenimiento y supervisar la telemetría en tiempo real”. Este levantamiento de información garantiza que la estructura de datos sea 100% representativa de la operación real, sirviendo como base sólida y validada para la construcción del diagrama de entidad-relación lógico y la posterior implementación del sistema.

| Usuario |        |
| ------- | ------ |
| Atributos | Descripción |
| id\_usuario  | Identificador único.  |
| id\_rol  | Clave foránea que define los permisos y nivel de acceso  |
| nombre\_completo  | Nombre y apellidos del usuario.  |
| email  | Correo electrónico institucional o personal (usado para login y notificaciones).  |
| password | la contraseña.  |
| telefono  | Número de contacto para avisos de emergencia.  |
| estado  | Estado de la cuenta (activo, suspendido, inactivo).  |

| Rol    |       |
| ------ | ----- |
| Atributos | Descripción |
| id\_rol  | Identificador único del rol.  |
| nombre\_rol  | Nombre del rol  |
| descripcion  | Detalle del alcance y responsabilidades del perfil.  |
| permisos  | Conjunto o matriz de permisos del sistema (lectura, escritura, asignación de órdenes, etc.).  |

| Cliente |       |
| ------- | ----- |
| Atributos | Descripción |
| id\_cliente | Identificador único del cliente. |
| razon\_social | Nombre o razón social de la persona natural o jurídica propietaria. |
| ruc | Número de Registro Único de Contribuyente o documento de identidad. |
| direccion\_fiscal | Dirección del domicilio fiscal o legal del cliente. |
| telefono\_contacto | Número telefónico principal de contacto. |
| email\_contacto | Correo electrónico corporativo o personal para facturación y avisos. |

| Instalación  |       |
| ------------ | ----- |
| Atributos | Descripción |
| id\_instalacion  | Identificador único de la instalación.  |
| nombre  | Nombre descriptivo de la planta o sede.  |
| id\_cliente  | Referencia al usuario o empresa propietaria.  |
| ubicacion\_lat | Coordenadas GPS (latitud, longitud) y dirección física.  |
| ubicacion\_long | Coordenadas GPS (latitud, longitud) y dirección física.  |
| direccion | ubicacion en calles  |
| capacidad\_nominal\_kw  | Potencia pico teórica total diseñada para la instalación (kWp).  |
| fecha\_puesta\_marcha  | Fecha de inicio de operaciones.  |
| estado\_operativo  | Estado general (operativa, en mantenimiento parcial, fuera de servicio).  |

| Panel Solar  |       |
| ------------ | ----- |
| Atributos | Descripción |
| id\_panel  | Identificador único del panel.  |
| id\_instalacion  | Instalación a la que pertenece.  |
| codigo\_serie  | Número de serie del fabricante.  |
| marca\_modelo  | Fabricante y modelo técnico  |
| potencia\_nominal\_w  | Potencia nominal de diseño en vatios (Wp).  |
| angulo\_inclinacion  | Configuración física de montaje (azimut e inclinación).  |
| orientacion | orientacion(Norte,sur,este,oeeste) |
| estado  | Condición actual (óptimo, degradado, dañado, desconectado).  |

| Sensor IoT  |       |
| ----------- | ----- |
| Atributos | Descripción |
| id\_sensor  | Identificador único del sensor.  |
| id\_panel  | Panel o inversor específico al que está acoplado (si aplica).  |
| id\_instalacion  | Instalación en la que opera.  |
| identificador\_hardware  | Identificador físico de red o dispositivo.  |
| tipo\_sensor  | Variable principal medida (corriente/voltaje DC, temperatura de celda, irradiancia solar, ambiental).  |
| mac\_address | identificador único  |
| frecuencia\_muestreo\_seg  | Intervalo de tiempo configurado entre cada telemetría.  |
| estado\_conexion  | Estado de conectividad (online, offline, batería baja).  |

| Medición  |       |
| --------- | ----- |
| Atributos | Descripción |
| id\_medicion  | Identificador único del registro de telemetría.  |
| id\_sensor  | Sensor emisor de la lectura.  |
| timestamp\_registro | Fecha, hora exacta y zona horaria de la captura.  |
| voltaje\_v  | Tensión eléctrica registrada.  |
| corriente\_a  | Intensidad de corriente registrada.  |
| potencia\_calculada\_w  | Potencia instantánea calculada |
| temperatura\_celda\_c  | Temperatura medida en la superficie del panel.  |
| irradiancia\_w\_m2  | Nivel de radiación solar capturada en el momento.  |

| Anomalía  |       |
| --------- | ----- |
| Atributos | Descripción |
| id\_anomalia  | Identificador único de la anomalía.  |
| id\_panel  | Componente donde se detectó el comportamiento inusual.  |
| id\_sensor | id del sensor |
| fecha\_deteccion  | Momento exacto en que el algoritmo o regla la identificó.  |
| tipo\_anomalia  | Categoría del fallo (hotspot, sombreado constante, degradación acelerada, circuito abierto).  |
| valor\_esperado  | Métricas de comparación para auditoría.  |
| valor\_leido  | Métricas de comparación para auditoría.  |
| severidad  | Nivel de criticidad (baja, media, alta, crítica).  |

| Alerta  |       |
| ------- | ----- |
| Atributos | Descripción |
| id\_alerta  | Identificador único de la alerta.  |
| id\_anomalia  | Anomalía que originó la alerta (si fue gatillada automáticamente).  |
| id\_instalacion  | Instalación afectada.  |
| fecha\_generacion  | Fecha y hora de emisión.  |
| mensaje  | Texto claro describiendo la advertencia.  |
| canal\_envio  | Vía de notificación empleada (SMS, correo, webhook, push).  |
| estado  | Ciclo de vida del aviso (no leída, atendida, silenciada).  |

| Incidencia  |       |
| ----------- | ----- |
| Atributos | Descripción |
| id\_incidencia  | Identificador único de la incidencia (ticket).  |
| id\_alerta  | Alerta previa que derivó en la incidencia (opcional).  |
| id\_instalacion  | Instalación impactada.  |
| titulo  | : Resumen conciso del problema.  |
| descripcion\_detallada  | Contexto técnico de la falla reportada.  |
| prioridad  | Urgencia de resolución (baja, media, alta, urgente).  |
| estado  | Flujo de trabajo (abierta, en diagnóstico, en mantenimiento, resuelta, cerrada).  |
| fecha\_apertura  | Marcas de tiempo del ciclo de vida del ticket.  |
| fecha\_cierre  | Marcas de tiempo del ciclo de vida del ticket.  |

| Orden de Mantenimiento  |       |
| ----------------------- | ----- |
| Atributos | Descripción |
| id\_orden  | Identificador único de la orden de trabajo (OT).  |
| id\_incidencia  | Incidencia asociada (si es correctivo).  |
| id\_instalacion  | Ubicación donde se efectuará el trabajo.  |
| tipo\_mantenimiento  | Clasificación del trabajo (preventivo, correctivo, predictivo/limpieza).  |
| fecha\_programada  | Fecha estimada para la ejecución.  |
| fecha\_ejecucion  | Fecha real de intervención.  |
| estado  | Estado de la OT (pendiente, asignada, en progreso, completada, cancelada).  |

| Técnico  |       |
| -------- | ----- |
| Atributos | Descripción |
| id\_tecnico  | Identificador único del técnico.  |
| id\_usuario  | Vínculo con la entidad Usuario para login y credenciales.  |
| codigo\_empleado  | Acreditación profesional o certificación técnica.  |
| especialidad  | Área de dominio (alta tensión, montaje mecánico, redes IoT, instrumentación).  |
| disponibilidad  | Estado laboral actual (disponible, en ruta, en servicio, de baja).  |

| Actividad de Mantenimiento  |  |
| ----- | ----- |
| Atributos | Descripción |
| id\_actividad  | Identificador único de la tarea.  |
| id\_orden  | Orden de mantenimiento a la que pertenece.  |
| id\_tecnico  | Técnico responsable de ejecutar la tarea.  |
| descripcion\_tarea  | Procedimiento específico realizado.  |
| tiempo\_estimado\_min  | Duración de la actividad para control de horas hombre.  |
| tiempo\_real\_min  | Duración de la actividad para control de horas hombre.  |
| resultado  | Resultado de la acción (exitosa, incompleta, requiere segunda visita).  |
| observaciones  | Comentarios técnicos adicionales o hallazgos secundarios.  |

| Repuesto  |       |
| --------- | ----- |
| Atributos | Descripción |
| id\_repuesto  | Identificador único del componente.  |
| codigo\_sku  | Código de inventario o catálogo del fabricante.  |
| nombre  | Denominación del repuesto (ej. fusible DC 15A, cable solar 4mm², conector MC4).  |
| stock\_actual  | Cantidad de unidades disponibles en bodega.  |
| costo\_unitario\_estandar  | Valor unitario monetario del ítem.  |

| Detalle de Presupuesto  |       |
| ----------------------- | ----- |
| Atributos | Descripción |
| id\_detalle\_presupuesto  | Identificador de la partida o renglón.  |
| id\_orden  | Orden de trabajo a la que se cotiza.  |
| id\_repuesto  | Repuesto cotizado (nullable si es mano de obra o servicio).  |
| concepto  | Descripción del ítem presupuestado (ej. "Reemplazo de conectores MC4")  |
| cantidad  | Unidades o número de horas cotizadas.  |
| precio\_unitario  | Tarifa aplicada por unidad.  |
| subtotal  | Total calculado ($cantidad\times precio\_unitario$).  |

| Costo Mantenimiento  |       |
| -------------------- | ----- |
| Atributos | Descripción |
| id\_costo\_mantenimiento  | Identificador del cierre contable de la orden.  |
| id\_orden  | Orden de trabajo liquidada.  |
| costo\_mano\_obra  | Suma acumulada de las horas hombre de los técnicos.  |
| costo\_materiales\_repuestos  | Gasto real en piezas y consumibles utilizados  |
| costo\_adicional\_viaticos  | Gastos por traslado, grúas o equipamiento de seguridad.  |
| costo\_total  | Suma total monetaria liquidada para la orden.  |
| moneda  | Código monetario de facturación (USD, PEN, EUR, etc.).  |
| fecha\_registro\_costo  | Fecha en que se cerró y aprobó la liquidación.  |


En conclusión, la selección de atributos para cada entidad responde de forma directa a las necesidades identificadas en las entrevistas de cada segmento objetivo. Esta estructura no solo garantiza la captura de datos clave para la gestión técnica y económica, sino que también asegura la consistencia y solidez necesarias para el desarrollo del modelo lógico.


## 3.3 Enfoque relacional

El diagrama entidad-relación conceptual utiliza la notación de Chen para representar de manera clara y visual las entidades, atributos y relaciones derivadas de las entrevistas. Se eligió esta notación debido a su alta claridad conceptual y su énfasis en los atributos y la naturaleza de las relaciones binarias y numéricas, lo que facilita la comprensión inicial del modelo antes de pasar al diseño lógico y físico.

> **Artefacto:** Enfoque Entidad-Relacion Conceptual

<p align="center">
  <img src="assets/Chapter-3/Solar_IOT_Entidad-Relacion_Conceptual.png" alt="Diagrama Entidad-Relacion Conceptual de SolarPulse IoT" width="800px">
</p>

### 3.3.1. Diagrama entidad-relación lógico 

El diagrama de entidad-relación lógico constituye la representación estructurada de la arquitectura de datos del sistema SolarPulse IoT. En esta etapa, el modelo integra detalladamente los atributos identificados y definidos previamente (tales como datos de identificación personal, credenciales, correos electrónicos y parámetros operativos técnicos entre otros), estableciendo las claves primarias y foráneas que formalizan las dependencias y tipos de relación entre cada entidad. Esta especificación lógica permite validar la coherencia conceptual de la información antes de proceder con el diseño e implementación de la base de datos a nivel físico.

> **Artefacto:** Enfoque Entidad-Relacion Lógico

<p align="center">
  <img src="assets/Chapter-3/Solar_IOT_Entidad-Relacion_Logico.png" alt="Diagrama Entidad-Relacion Lógico de SolarPulse IoT" width="800px">
</p>

<div style="page-break-before: always;"></div>

## 3.4 Enfoque no relacional

Mientras que el modelo relacional implementado en Microsoft SQL Server estructura la información mediante 25 tablas normalizadas para garantizar la integridad referencial y eliminar la redundancia, el enfoque no relacional (NoSQL) de SolarPulse IoT adopta un paradigma orientado a documentos en formato BSON (Binary JSON) sobre MongoDB. En esta arquitectura, el diseño del esquema se rige por los patrones de acceso de la aplicación: las entidades que se consultan, visualizan o actualizan de manera conjunta en los tableros de monitoreo y en las operaciones de mantenimiento de campo se consolidan dentro de una misma estructura documental.
De esta manera, las 25 tablas del diagrama físico normalizado se reorganizan estratégicamente en 14 colecciones. Las 11 tablas restantes (Permiso, Rol_Permiso, Tecnico, Especialidad, Tecnico_Especialidad, Distribuidora, Panel_Solar, Sensor_iot, Actividad_mantenimiento, Detalle_presupuesto y Costo_mantenimiento) se integran como subdocumentos o arreglos embebidos dentro de sus colecciones principales, logrando tres objetivos técnicos clave:
- **Ingesta masiva de telemetría IoT (RNF-3 y RNF-4):** Permite absorber más de 1,000 lecturas por segundo y escalar ante un crecimiento anual del 100% agrupando las series temporales en cubetas horarias y diarias.
- **Lecturas operativas sin uniones costosas (RNF-5 y RNF-10):** Reduce las consultas que en SQL requieren hasta 6 operaciones JOIN consecutivas a una sola lectura directa de documento en menos de 3 segundos.
- **Gobernanza e integridad documental (RNF-2 y VE-08):** A pesar de su flexibilidad para admitir sensores multimarca (RNF-6), cada colección aplica reglas estrictas de validación mediante $jsonSchema (tipos BSON, campos obligatorios, rangos numéricos y enumeraciones de estado), manteniendo coherencia total con la base de datos relacional (VE-11).

### 3.4.1. Colecciones 

En el diseño del componente no relacional de SolarPulse IoT, la información se organiza a través de 14 colecciones de documentos BSON que consolidan las 25 tablas del modelo relacional. Esta agrupación lógica elimina las tablas puente de relaciones muchos a muchos (Rol_Permiso y Tecnico_Especialidad) y anida las entidades dependientes dentro de sus documentos raíz.
A continuación, se presenta la matriz completa de las 14 colecciones implementadas e importadas en MongoDB, detallando qué tablas relacionales absorben y cómo estructuran sus subdocumentos:

| N° | Colección en MongoDB | Tablas SQL Equivalentes | Descripción de la Estructura Documental | Patrones Aplicados |
|---|---|---|---|---|
| 1 | roles | Rol, Permiso, Rol_Permiso | Almacena cada perfil de acceso (Administrador, Tecnico, ClienteFinal) e incluye el arreglo embebido permisos: [{ codigo, descripcion }]. | Embedding |
| 2 | usuarios | Usuario, Tecnico, Especialidad, Tecnico_Especialidad | Gestiona las cuentas y credenciales. Embebe la referencia extendida rol: { rol_id, nombre_rol }, referencia a cliente_id e incorpora el subdocumento opcional perfil_tecnico con su arreglo especialidades: [...] solo para usuarios de soporte. | Embedding, Extended Reference, Referencing. |
| 3 | clientes | Cliente | Catálogo maestro de propietarios residenciales y corporativos (razon_social, tipo_documento, nro_documento, direccion_fiscal, contacto). | Referencing |
| 4 | tarifas | Tarifa_electrica, Distribuidora | Registra los pliegos tarifarios (BT5A, BT5B), el costo_kwh en Decimal128 y embebe el subdocumento distribuidora: { nombre } (Luz del Sur S.A.A., Enel Distribución Perú). | Embedding, Referencing |
| 5 | factores_emision | Factor_emision | Almacena los coeficientes de conversión ambiental de la red (nombre_red, kg_co2_kwh, anio_vigencia) para el cálculo de huella de carbono. | Referencing |
| 6 | modelos_panel | Modelo_panel | Catálogo técnico de módulos fotovoltaicos homologados con marca, modelo y potencia_nominal_w. | Referencing |
| 7 | repuestos | Repuesto | Inventario de componentes y materiales (codigo_sku, nombre, stock_actual, costo_unitario_estandar) con control de stock independiente. | Referencing |
| 8 | instalaciones | Instalacion, Panel_Solar, Sensor_iot | Documento central del sistema. Incluye coordenadas GeoJSON (ubicacion), referencias extendidas a cliente, tarifa y factor_emision, el arreglo anidado paneles[] (con modelo y sensores[]), el arreglo alertas_recientes[] (últimas 5) y resumen. | Embedding, Extended Reference, Subset |
| 9 | mediciones | Medicion | Agrupa las lecturas de telemetría por sensor y ventana horaria (lecturas[]), manteniendo referencias (sensor_id, panel_id, instalacion_id) y métricas precalculadas en resumen. | Referencing |
| 10 | consumos_energia | Consumo_energia | Agrupa los intervalos de demanda eléctrica (cada 15 min) por instalación y por día en el arreglo registros[], junto con el total diario en resumen. | Referencing |
| 11 | anomalias | Anomalia | Registra desviaciones térmicas o eléctricas (Hotspot, Sombreado, Degradacion, Circuito abierto) con referencias directas a sensor_id, panel_id e instalacion_id. | Referencing, Extended Reference |
| 12 | alertas | Alerta | Historial completo de notificaciones enviadas (WhatsApp, Correo, SMS, Push) en lenguaje no técnico, incluyendo referencias extendidas a anomalia e instalacion. | Referencing, Extended Reference |
| 13 | incidencias | Incidencia | Tickets operativos abiertos ante fallas que registran tiempo_inactivo_min, perdida_estimada_pen, referencias a alerta_id y anomalia_id, y referencia extendida a instalacion. | Referencing, Extended Reference |
| 14 | ordenes_mantenimiento | Orden_mantenimiento, Actividad_mantenimiento, Detalle_presupuesto, Costo_mantenimiento | Consolida la orden de trabajo con referencias extendidas a instalacion y tecnico, el arreglo de tareas actividades[], el arreglo presupuesto[] y el cierre contable en el subdocumento costo. | Embedding, Referencing, Extended Reference |


### 3.4.2. Validacion de esquema

En esta sección se presentan las validaciones del esquema de las bases de datos relacional y no relacional implementadas en SQL Server y MongoDB, respectivamente. Mientras que SQL Server aplica restricciones declarativas mediante cláusulas PRIMARY KEY, FOREIGN KEY, UNIQUE y DEFAULT sobre sus 25 tablas, MongoDB garantiza la calidad estructural de sus 14 colecciones mediante validadores nativos $jsonSchema con nivel validationLevel: "strict" y acción validationAction: "error", rechazando cualquier inserción o actualización que incumpla los tipos BSON, campos obligatorios (required) o dominios de valores (enum).

| Código | Base de datos | Validación | Regla / Mecanismo Técnico Aplicado | Resultado esperado |
|---|---|---|---|---|
| VE-01 | SQL Server | Existencia de tablas | Ejecución de los 25 bloques CREATE TABLE y la vista vw_Incidencia_Instalacion en SolarPulseIoT. | 25 tablas y 1 vista creadas correctamente. |
| VE-02 | MongoDB | Existencia de colecciones | Ejecución de db.createCollection() para las 14 colecciones del modelo documental. | 14 colecciones creadas correctamente. |
| VE-03 | SQL Server | Tipos de datos y columnas | Uso de DECIMAL(12,2) para costos, DATETIME2(3) para telemetría y NVARCHAR para cadenas Unicode. | Estructura conforme al modelo físico. |
| VE-04 | MongoDB | Estructura de documentos | Uso de bsonType: "decimal" (Decimal128) para moneda/energía, "date" para marcas temporales, "object" y "array". | Campos y tipos BSON correctos. |
| VE-05 | SQL Server | Claves primarias y foráneas | 25 restricciones PK_ (IDENTITY y compuestas) y 26 restricciones FK_ con integridad referencial. | Relaciones correctamente definidas. |
| VE-06 | MongoDB | Identificadores y referencias | Validación de bsonType: "objectId" en _id y en campos de referencia (instalacion_id, alerta_id, anomalia_id). | Documentos identificados correctamente. |
| VE-07 | SQL Server | Restricciones UNIQUE y DEFAULT | Restricciones UQ_ simples (email, nro_documento, codigo_sku, mac_address) y compuestas (marca+modelo, orden+repuesto). | Reglas de integridad aplicadas. |
| VE-08 | MongoDB | Validación mediante JSON Schema | Reglas $jsonSchema con required, enum (estados, severidades, prioridades), minimum y maxItems (60 en mediciones, 5 en Subset). | Documentos que cumplen el esquema. |
| VE-09 | SQL Server | Integridad referencial | Bloqueo de registros huérfanos mediante FOREIGN KEY ... ON DELETE NO ACTION. | Sin referencias inválidas. |
| VE-10 | MongoDB | Integridad de referencias | Correspondencia exacta de ObjectId entre catálogos maestros, instalaciones, cadena de fallas y órdenes de trabajo. | Referencias existentes en otras colecciones. |
| VE-11 | Ambas | Consistencia de información | Carga de los mismos casos de estudio derivados de las entrevistas (Planta VES, Residencia Salazar, Katia, Técnico TEC-001). | Datos coherentes entre plataformas. |
| VE-12 | Ambas | Rendimiento de consultas | Comparativa de planes de ejecución con índices no agrupados (INCLUDE) en SQL Server e índices compuestos/2dsphere en MongoDB. | Consultas ejecutadas y tiempos registrados (< 3 s). |

### 3.4.3. Patrones de modelado de datos 

A diferencia del enfoque relacional, cuyo diseño se rige por las formas normales para eliminar la duplicidad de datos, en una base de datos documental como MongoDB el esquema se modela en función de cómo la aplicación consulta y actualiza la información: qué entidades se visualizan juntas en pantalla, cuál es su cardinalidad y qué colecciones crecen de forma continua. Para SolarPulse IoT, la transformación de las 25 tablas relacionales en 14 colecciones documentales se fundamenta principalmente en cuatro patrones estructurales (Embedding, Referencing, Extended Reference y Subset), complementados por patrones de series de tiempo y cálculo previo para satisfacer las historias de usuario (US-01 a US-15) y los atributos de calidad (RNF-1 a RNF-10).

**Tabla 1. Patrones de modelado de datos aplicados en SolarPulse IoT**

| Patrón principal | Problema que resuelve | Aplicación específica en SolarPulse IoT | Requisitos asociados |
|---|---|---|---|
| 1. Embebido (Embedding) | Entidades con relación 1:1 o 1:pocos que siempre se consultan o actualizan al mismo tiempo. | - Permisos[] dentro de roles.<br>- Distribuidora dentro de tarifas.<br>- Paneles[] y sensores[] dentro de instalaciones.<br>- Actividades[], presupuesto[] y costo dentro de ordenes_mantenimiento. | RNF-1, RNF-10, US-02, US-03, US-04, US-12 a US-15 |
| 2. Referencia (Referencing) | Relaciones 1:muchos acotadas o ilimitadas y catálogos maestros compartidos que se actualizan de manera independiente. | - Vínculo mediante ObjectId desde mediciones, consumos_energia, anomalias, alertas, incidencias y ordenes_mantenimiento hacia instalaciones.<br>- Trazabilidad anomalia_id → alerta_id → incidencia_id.<br>- Colecciones maestras independientes (clientes, tarifas, factores_emision, modelos_panel, repuestos). | RNF-4, RNF-9, US-06 a US-10 |
| 3. Referencia Extendida (Extended Reference) | Cuellos de botella por exceso de operaciones $lookup (equivalentes a JOIN) al consultar vistas operativas frecuentes. | - Copia del identificador junto con los atributos descriptivos inmutables o de baja mutabilidad en usuarios (rol), instalaciones (cliente, tarifa, factor_emision, paneles.modelo), alertas, incidencias y ordenes_mantenimiento (instalacion, tecnico, repuesto). | RNF-5, RNF-10, US-15 |
| 4. Subconjunto (Subset) | Documentos principales sobrecargados por historiales extensos de los cuales la interfaz solo muestra los eventos más recientes. | - La colección instalaciones almacena únicamente el arreglo alertas_recientes[] limitado a las 5 últimas alertas para carga inmediata en el dashboard móvil, mientras que el historial completo reside en la colección alertas. | RNF-5, US-08 |

#### a) Patrón de Documentos Embebidos (Embedding)

- **Fundamento técnico:** Consiste en anidar objetos o arreglos de subdocumentos directamente dentro del documento padre cuando existe una relación de contenencia (1:1 o 1:pocos acotado) y ambos conjuntos de datos se consultan simultáneamente. Esto garantiza que una sola operación de lectura a disco recupere toda la entidad compuesta y que las actualizaciones múltiples ocurran de forma atómica a nivel de documento.
- **Implementación en SolarPulse IoT:**

```javascript
// Ejemplo de Embedding en "ordenes_mantenimiento": actividades, presupuesto y costo anidados
{
  "_id": ObjectId("6740a1f0c3b5e2a1d4f00101"),
  "tipo_mantenimiento": "Correctivo",
  "fecha_programada": ISODate("2026-11-02T00:00:00Z"),
  "fecha_ejecucion": ISODate("2026-11-02T00:00:00Z"),
  "estado": "En progreso",
  "actividades": [
    {
      "actividad_id": ObjectId("6740a1f0c3b5e2a1d4f00111"),
      "descripcion_tarea": "Revisión térmica e inspección de cableado en celda afectada",
      "tiempo_estimado_min": 60,
      "tiempo_real_min": 50,
      "resultado": "Exitosa",
      "observaciones": "Se verificó el estado de la línea y se preparó el cambio de conectores."
    }
  ],
  "presupuesto": [
    {
      "repuesto": {
        "repuesto_id": ObjectId("6740a1f0c3b5e2a1d4f00092"),
        "codigo_sku": "REP-CAB-10AWG",
        "nombre": "Cable Solar fotovoltaico 10 AWG"
      },
      "cantidad": NumberDecimal("5.00"),
      "precio_unitario": NumberDecimal("4.20"),
      "subtotal": NumberDecimal("21.00")
    }
  ],
  "costo": {
    "costo_mano_obra": NumberDecimal("120.00"),
    "costo_materiales_repuestos": NumberDecimal("21.00"),
    "costo_adicional_viaticos": NumberDecimal("20.00"),
    "costo_total": NumberDecimal("161.00"),
    "moneda": "PEN",
    "fecha_registro_costo": ISODate("2026-11-02T14:00:00Z")
  }
}
```

#### b) Patrón de Referencias (Referencing)

- **Fundamento técnico:** Consiste en almacenar el identificador único (_id de tipo ObjectId) de un documento origen dentro de otro documento, de forma análoga a una clave foránea relacional. Se aplica obligatoriamente cuando la relación es 1:muchos de crecimiento continuo (evitando superar el límite físico de 16 MB por documento en BSON) o cuando una entidad maestra es compartida por múltiples documentos y sufre actualizaciones independientes.
- **Implementación en SolarPulse IoT:**

```javascript
// Ejemplo de Referencing en "incidencias": trazabilidad hacia alerta, anomalía e instalación
{
  "_id": ObjectId("6740a1f0c3b5e2a1d4f00081"),
  "alerta_id": ObjectId("6740a1f0c3b5e2a1d4f00074"),
  "anomalia_id": ObjectId("6740a1f0c3b5e2a1d4f00064"),
  "instalacion": {
    "instalacion_id": ObjectId("6740a1f0c3b5e2a1d4f00011"),
    "nombre": "Planta Industrial VES - Techo Norte"
  },
  "titulo": "Sobrecalentamiento (Hotspot) en Panel Techo Norte",
  "descripcion_detallada": "El sensor IoT detectó una temperatura anómala de celda superior a 68°C con caída de rendimiento.",
  "prioridad": "Alta",
  "estado": "Abierta",
  "fecha_apertura": ISODate("2026-11-01T10:05:00Z"),
  "fecha_cierre": null,
  "tiempo_inactivo_min": 45,
  "perdida_estimada_pen": NumberDecimal("320.50")
}
```

#### c) Patrón de Referencia Extendida (Extended Reference)

- **Fundamento técnico:** Cuando se utiliza Referencing puro, mostrar una tabla o pantalla de resumen obliga al motor de base de datos a ejecutar múltiples etapas $lookup para recuperar nombres o códigos de otras colecciones. El patrón de Referencia Extendida resuelve este problema almacenando, junto al ObjectId de referencia, un subdocumento con los atributos descriptivos más consultados y de baja frecuencia de cambio del documento destino.
- **Implementación en SolarPulse IoT:**

```javascript
// Ejemplo de Referencia Extendida en "alertas": incluye datos clave de anomalía e instalación
{
  "_id": ObjectId("6740a1f0c3b5e2a1d4f00074"),
  "anomalia": {
    "anomalia_id": ObjectId("6740a1f0c3b5e2a1d4f00064"),
    "tipo_anomalia": "Hotspot",
    "severidad": "Alta"
  },
  "instalacion": {
    "instalacion_id": ObjectId("6740a1f0c3b5e2a1d4f00011"),
    "nombre": "Planta Industrial VES - Techo Norte"
  },
  "fecha_generacion": ISODate("2026-11-01T10:01:00Z"),
  "mensaje": "Se ha detectado un punto de calor elevado en el panel de la planta norte. Requiere revisión.",
  "recomendacion": "Verificar la limpieza y libre sombra de la celda afectada.",
  "canal_envio": "WhatsApp",
  "estado": "No leida"
}
```

#### d) Patrón de Subconjunto (Subset)

- **Fundamento técnico:** Cuando una entidad principal tiene asociada una colección de eventos que crece indefinidamente (como miles de alertas a lo largo de los años), pero la interfaz de usuario del sistema solo muestra de forma inmediata la fracción más reciente, el patrón Subconjunto almacena una copia acotada de los últimos N elementos dentro del documento principal y conserva la totalidad histórica en una colección separada. Esto mantiene el documento de trabajo liviano en memoria RAM (Working Set) y evita lecturas secundarias en la carga inicial.
- **Implementación en SolarPulse IoT:**

```javascript
// Actualización atómica del patrón Subset: inserta la nueva alerta y conserva solo las 5 más recientes
db.instalaciones.updateOne(
  { _id: ObjectId("6740a1f0c3b5e2a1d4f00011") },
  {
    $push: {
      alertas_recientes: {
        $each: [{
          alerta_id: ObjectId("6740a1f0c3b5e2a1d4f00074"),
          fecha_generacion: ISODate("2026-11-01T10:01:00Z"),
          mensaje: "Se ha detectado un punto de calor elevado en el panel de la planta norte. Requiere revisión.",
          estado: "No leida"
        }],
        $sort: { fecha_generacion: -1 },
        $slice: 5
      }
    }
  }
);
```

### Anti-patrones evitados

MongoDB también documenta antipatrones de diseño, es decir, prácticas que degradan el rendimiento, como los arreglos sin límite o la creación de un número excesivo de colecciones (MongoDB, Inc., s. f.-f, s. f.-g). La Tabla 3 resume cómo el modelo de SolarPulse IoT los evita.

**Tabla 3. Anti-patrones de MongoDB evitados**

| Anti-patrón | Cómo se evitó en el modelo |
|---|---|
| Arreglos sin límite | Las mediciones y consumos no se embeben en la instalación; las cubetas tienen máximo 60 lecturas (mediciones) o 96 registros (consumos) y alertas_recientes máximo 5 elementos. |
| Documentos demasiado grandes (más de 16 MB) | Solo se embeben datos acotados (permisos, paneles, sensores, actividades, presupuesto); lo que crece con el tiempo va en su propia colección. |
| Exceso de $lookup | Las referencias extendidas dejan en cada documento los datos que se muestran en pantalla. |
| Demasiadas colecciones | Las 25 tablas relacionales se agrupan en 14 colecciones; las tablas intermedias Rol_Permiso y Tecnico_Especialidad desaparecen. |
| Datos duplicados sin control | Solo se copian campos estables y se documenta cuándo deben actualizarse. |


# CAPÍTULO IV: IMPLEMENTACIÓN DE BASE DE DATOS

## 4.1. Sistemas de gestión de base de datos

Para la persistencia, integridad y disponibilidad operativa de la plataforma SolarPulse IoT, la selección del Sistema de Gestión de Bases de Datos Relacionales (RDBMS) representa una decisión crítica de arquitectura. El sistema debe responder simultáneamente a la ingesta continua de series temporales provenientes de sensores de corriente, voltaje y temperatura (requisitos no funcionales RNF-3 y RNF-4), así como a la gestión transaccional estricta de incidencias, trazabilidad de roles, clientes, órdenes de trabajo y control financiero de mantenimientos (requisitos US-01 a US-15 y RNF-2).

### 4.1.1 Evaluación y elección del sistema de gestión de base de datos relacional

Para determinar el motor idóneo, se evaluaron cinco de los RDBMS más consolidados de la industria bajo criterios directamente alineados a las exigencias de SolarPulse IoT: modelo de licenciamiento y costo total de propiedad (TCO), soporte para particionamiento temporal e ingesta masiva (series de tiempo), mecanismos de alta disponibilidad y recuperación ante desastres (RTO/RPO), madurez del ecosistema de herramientas de administración y compatibilidad con el entorno de desarrollo del proyecto.

| Criterio de Evaluación | Microsoft SQL Server | PostgreSQL | MySQL | Oracle Database | MariaDB |
| ---------------------- | -------------------- | ---------- | ------ | --------------- | ------- |
| Licenciamiento y Costos | Propietario comercial. Cuenta con ediciones gratuitas (Express limitada a 10 GB y 1.4 GB RAM, y Developer para pruebas). Las licencias estándar/enterprise por núcleo conllevan costos elevados. | Código abierto permisivo (Licencia PostgreSQL / estilo MIT). Completamente gratuito para cualquier escala sin costos de licencias ni límites de hardware. | Dual (GPL v2 y Comercial bajo Oracle). La versión Community es gratuita, pero extensiones empresariales y soporte oficial requieren suscripción de pago. | Comercial propietario de alto costo corporativo. Ofrece versión gratuita Free/XE sujeta a fuertes restricciones de CPU, memoria y almacenamiento. | Código abierto (GPL v2). Proyecto comunitario abierto derivado de MySQL, gratuito sin restricciones de funcionalidad base. |
| Ingesta Masiva y Telemetría IoT | Alto rendimiento con soporte para índices columnares (Clustered Columnstore Indexes), particionamiento de tablas y compresión nativa. Ingesta por lotes optimizada vía BULK INSERT / bcp. | Excepcional manejo de series temporales. Soporta particionamiento declarativo nativo, índices BRIN de muy bajo peso y extensibilidad transparente mediante extensiones como TimescaleDB. | Adecuado para lecturas rápidas con motor InnoDB, pero experimenta mayor contención de escritura en concurrencia masiva sin particionamientos avanzados. | Rendimiento sobresaliente a nivel empresarial con particionamiento avanzado e ingesta paralela, pero con una sobrecarga operativa y de configuración alta. | Rendimiento de escritura superior a MySQL gracias al motor de almacenamiento Aria y soporte de particionamiento estándar. |
| Integridad Transaccional y ACID | Cumplimiento ACID completo y estricto. Excelente aislamiento con soporte para Snapshot Isolation mediante tempdb. | Cumplimiento ACID robusto mediante MVCC (Multi-Version Concurrency Control) maduro sin bloqueos de lectura/escritura. | Cumplimiento ACID en motor InnoDB. La consistencia en cargas mixtas de alta escritura y lectura analítica requiere ajustes finos de buffers. | Estándar de la industria en consistencia y transaccionalidad ACID para entornos corporativos de misión crítica. | Cumplimiento ACID estricto con motores InnoDB/XtraDB. |
| Particionamiento y Escalabilidad | Particionamiento nativo horizontal disponible en ediciones Enterprise y Standard (desde SQL Server 2016 SP1). Requiere esquemas de funciones y esquemas de partición explícitos. | Particionamiento nativo declarativo por rango, lista o hash desde la versión 10+. Facilidad de automatización de particiones por fechas (clave para telemetría). | Particionamiento horizontal disponible (Range, List, Hash), con limitaciones en claves foráneas en tablas particionadas según versión de motor. | Particionamiento extremadamente avanzado (Composite, Interval, List, Range), con costo de licenciamiento adicional en entornos comerciales. | Particionamiento por rango y lista disponible, pero con ciertas restricciones en interoperabilidad con motores de almacenamiento secundarios. |
| Recuperabilidad y Respaldo (RNF-7) | Respaldo diferencial, completo y de registros de transacciones (Point-in-Time Recovery). Grupos de disponibilidad Always On en niveles avanzados. | Copias de seguridad completas y continuas mediante WAL (Write-Ahead Logging) y Point-in-Time Recovery (PITR) nativo sin costo adicional. | Soporte de respaldos físicos y lógicos (mysqldump, MySQL Enterprise Backup); replicación nativa Maestro-Esclavo y Group Replication. | Soluciones líderes como Oracle RMAN (Recovery Manager) y Data Guard, orientadas a RTO y RPO mínimos en banca e industria pesada. | Soporte para copias consistentes mediante herramientas como Mariabackup y replicación síncrona multimaster con Galera Cluster. |
| Herramientas de Administración | SQL Server Management Studio (SSMS) y Azure Data Studio: completas, intuitivas y con análisis gráfico de planes de ejecución. | pgAdmin, DBeaver, psql y DataGrip: ecosistema multiplataforma flexible y maduro. | MySQL Workbench y herramientas web (phpMyAdmin), funcionales pero con perfiles analíticos más básicos. | Oracle SQL Developer y Enterprise Manager: potentes pero con interfaces complejas y curvas de aprendizaje pronunciadas. | HeidiSQL, phpMyAdmin, DBeaver: herramientas ligeras y de rápida configuración. |
| Compatibilidad con el Entorno de Trabajo | Alineación directa con el plan de estudios del curso de Base de Datos y herramientas de modelado de la universidad. | Alta compatibilidad general, estándar en arquitecturas de microservicios e IoT en la nube. | Alta disponibilidad en servidores LAMP y entornos web generales. | Complejidad de despliegue en entornos locales y requisitos pesados de recursos computacionales. | Compatible con el ecosistema de librerías y conectores de MySQL. |

---

**Justificación de la Elección: Microsoft SQL Server**

Para el desarrollo del producto SolarPulse IoT en el marco del proyecto académico, se ratifica la selección de Microsoft SQL Server como el RDBMS principal por las siguientes consideraciones técnicas:
* Soporte robusto para consultas analíticas y series de tiempo: Dispone de soporte nativo para Clustered Columnstore Indexes y particionamiento por rangos de fecha en su tabla Medicion, lo cual permite atender con solvencia el volumen de ingesta exigido por la telemetría (RNF-3) y garantizar tiempos de respuesta menores a 3 segundos en métricas agregadas (RNF-5).
* Potencia y madurez en gobernanza de datos (T-SQL y SSMS): El ecosistema de SQL Server Management Studio (SSMS) ofrece herramientas de primer nivel para la creación de procedimientos almacenados, desencadenadores (triggers) para la detección automatizada de anomalías a partir de mediciones (US-06) y optimización de planes de ejecución.
* Coherencia curricular y viabilidad de entrega: Dado que Microsoft SQL Server es el estándar adoptado en el curso, su utilización maximiza el aprovechamiento del tiempo de desarrollo, elimina la fricción técnica por incompatibilidad de sintaxis DDL/DML y garantiza una verificación directa por parte del docente respecto al diagrama físico y la implementación relacional.

## 4.2. Diagramas de datos

### 4.2.1. Diagrama entidad-relación físico

Presentación del Diagrama Físico Sin Normalizar
En este repositorio se presenta el desarrollo del Diagrama Físico de la Base de Datos, elaborado mediante un Diagrama Entidad-Relación (ERD).
Como parte del desarrollo del proyecto, se tomó como referencia el Diagrama Lógico de la Base de Datos, en el cual se encuentran definidos con mayor precisión los atributos, entidades y relaciones necesarias para representar los requerimientos del sistema.
El propósito del diagrama físico sin normalizar es realizar una primera representación de cómo se organizarían los datos dentro de una estructura de base de datos, considerando la información identificada durante el análisis de los requerimientos del sistema.
Esta representación permite visualizar las entidades y sus respectivos atributos antes de aplicar las reglas de normalización. De esta manera, se busca mantener una correspondencia entre los requerimientos planteados y la información que deberá ser almacenada, evitando la pérdida de datos importantes y asegurando que la base de datos pueda soportar las funcionalidades esperadas por los usuarios.

> **Artefacto:** Enfoque Entidad-Relacion Físico sin Normalizar

<p align="center">
  <img src="assets/Chapter-4/Diagrama_fisico_sin_Normalizar.png" alt="Diagrama Entidad-Relacion Físico sin Normalizar de SolarPulse IoT" width="800px">
</p>

Presentación del Diagrama Físico Normalizado
En esta sección se presenta el Diagrama Físico Normalizado, elaborado a partir del modelo previamente definido y aplicando los principios de normalización de bases de datos.
La normalización permite organizar la información de manera estructurada, reduciendo la redundancia de datos y evitando problemas relacionados con la inserción, actualización y eliminación de información.
A partir del modelo sin normalizar, se identifican y separan los datos que corresponden a diferentes entidades, estableciendo las relaciones necesarias entre ellas mediante claves primarias y claves foráneas.
El resultado es una estructura de base de datos más consistente y organizada, que facilita el almacenamiento, consulta y mantenimiento de la información.
Este diagrama representa la estructura física propuesta para el sistema y sirve como referencia para una posterior implementación de las tablas y relaciones en un Sistema Gestor de Bases de Datos (SGBD).

> **Artefacto:** Enfoque Entidad-Relacion Físico Normalizado

<p align="center">
  <img src="assets/Chapter-4/Diagrama_fisco_Normalizado.png" alt="Diagrama Entidad-Relacion Físico Normalizado de SolarPulse IoT" width="800px">
</p>

Objetivo de los Diagramas
Los diagramas desarrollados tienen como finalidad representar progresivamente la estructura de la base de datos, partiendo de la información identificada en los requerimientos del sistema hasta llegar a una estructura organizada y preparada para su implementación.
El proceso permite:
* Identificar las entidades necesarias para el sistema.
* Definir los atributos correspondientes a cada entidad.
* Establecer las relaciones entre las diferentes entidades.
* Identificar las claves primarias y claves foráneas.
* Reducir la redundancia de información mediante la normalización.
* Mantener la integridad y consistencia de los datos.
* Facilitar la posterior implementación de la base de datos.

<div style="page-break-before: always;"></div>


### 4.2.2. Diagrama de documentos

El diagrama de documentos representa la estructura física de la base de datos no relacional de SolarPulse IoT implementada en MongoDB. A diferencia del diagrama entidad-relación físico del modelo relacional, en este diagrama cada caja representa una colección y muestra la forma de sus documentos: los campos, su tipo de dato BSON, los subdocumentos y arreglos embebidos, y las referencias hacia otras colecciones. El diagrama se elaboró a partir del diagrama físico normalizado, de las colecciones de la sección 3.4.1 y de los patrones de modelo de datos descritos en la sección 3.4.3. Este paso al modelo físico documental sigue el enfoque de modelado conceptual, lógico y físico para MongoDB que describen Coupal et al. (2023).

> **Artefacto:** Diagrama de documentos realizado en Mongodb Compass

<p align="center">
  <img src="assets/Chapter-4/Diagrama_documento_SolarPulseIoT.png" alt="Diagrama de documentos en Mongodb Compass de SolarPulse IoT" width="800px">
</p>

#### Notación del diagrama de documentos

El diagrama utiliza una representación orientada a documentos, en la cual cada caja corresponde a una colección de MongoDB y sus elementos internos representan campos, subdocumentos y arreglos BSON. Las líneas continuas indican referencias mediante ObjectId o valores extendidos entre colecciones. Por otra parte, los datos mostrados dentro de un mismo documento forman parte de patrones de embedding, subset o referencia extendida.

La lectura del diagrama comienza en la colección central **instalaciones**, que contiene embebidos sus paneles y, dentro de cada panel, sus sensores. A la derecha se ubican los catálogos que la instalación referencia: **clientes**, **tarifas** con su distribuidora, **factores_emision** y **modelos_panel**. Las colecciones **mediciones** y **consumos_energia** almacenan las series de tiempo agrupadas por hora y por día.

La parte superior representa la cadena operativa ante una falla: una anomalía detectada genera una alerta; la alerta puede derivar en una incidencia y esta, a su vez, da origen a una orden de mantenimiento. La orden concentra las actividades realizadas, el presupuesto de repuestos y el costo final. Finalmente, **usuarios** y **roles** controlan el acceso a la plataforma, mientras que **repuestos** mantiene el inventario de componentes.

#### Correspondencia entre el modelo relacional y el modelo documental

| Tabla (modelo relacional) | Ubicación en el modelo documental | Decisión |
|---|---|---|
| Rol | roles | Colección propia. |
| Permiso | roles.permisos[] | Arreglo embebido: un rol tiene pocos permisos y se leen juntos. |
| Rol_Permiso | Desaparece | La relación N:M queda resuelta por el arreglo permisos. |
| Usuario | usuarios | Colección propia con referencia extendida a su rol. |
| Tecnico | usuarios.perfil_tecnico | Subdocumento opcional (relación 1:1 con Usuario). |
| Especialidad | usuarios.perfil_tecnico.especialidades[] | Arreglo de textos (catálogo pequeño). |
| Tecnico_Especialidad | Desaparece | La relación N:M queda resuelta por el arreglo especialidades. |
| Cliente | clientes | Colección propia. |
| Tarifa_electrica | tarifas | Colección propia (compartida por muchas instalaciones). |
| Distribuidora | tarifas.distribuidora | Subdocumento (solo contiene el nombre). |
| Factor_emision | factores_emision | Colección propia (catálogo que cambia por año). |
| Instalacion | instalaciones | Colección propia, documento central del modelo. |
| Panel_Solar | instalaciones.paneles[] | Arreglo embebido (1 a pocos, se leen con la instalación). |
| Modelo_panel | modelos_panel + paneles.modelo | Catálogo propio y copia de sus datos en cada panel. |
| Sensor_iot | instalaciones.paneles[].sensores[] | Arreglo embebido dentro de su panel. |
| Medicion | mediciones | Colección propia con patrón Bucket (sensor y hora). |
| Consumo_energia | consumos_energia | Colección propia con patrón Bucket (instalación y día). |
| Anomalia | anomalias | Colección propia (crece sin límite). |
| Alerta | alertas | Colección propia y las 5 últimas copiadas en la instalación. |
| Incidencia | incidencias | Colección propia con referencias a alerta y anomalía. |
| Orden_mantenimiento | ordenes_mantenimiento | Colección propia que agrupa todo el trabajo. |
| Actividad_mantenimiento | ordenes_mantenimiento.actividades[] | Arreglo embebido (solo existe en su orden). |
| Detalle_presupuesto | ordenes_mantenimiento.presupuesto[] | Arreglo embebido con referencia al repuesto. |
| Costo_mantenimiento | ordenes_mantenimiento.costo | Subdocumento (1 liquidación por orden). |
| Repuesto | repuestos | Colección propia (inventario que cambia por separado). |

#### Relaciones entre colecciones

| Origen (campo) | Destino | Card. | Propósito |
|---|---|---|---|
| usuarios.rol.rol_id | roles | N:1 | Rol y permisos del usuario. |
| usuarios.cliente_id | clientes | N:1 | Cliente al que pertenece el usuario. |
| instalaciones.cliente.cliente_id | clientes | N:1 | Propietario de la instalación. |
| instalaciones.tarifa.tarifa_id | tarifas | N:1 | Tarifa eléctrica contratada. |
| instalaciones.factor_emision.factor_emision_id | factores_emision | N:1 | Factor de CO2 de la red. |
| instalaciones.paneles.modelo.modelo_panel_id | modelos_panel | N:1 | Modelo de cada panel. |
| instalaciones.alertas_recientes.alerta_id | alertas | N:1 | Últimas 5 alertas (Subset). |
| mediciones.sensor_id | instalaciones.paneles[].sensores[] | N:1 | Sensor e instalación de la lectura. |
| mediciones.instalacion_id | instalaciones | N:1 | Instalación de la lectura. |
| consumos_energia.instalacion_id | instalaciones | N:1 | Instalación que consume. |
| anomalias.instalacion_id | instalaciones | N:1 | Instalación de la anomalía. |
| alertas.anomalia.anomalia_id | anomalias | N:1 | Anomalía que originó la alerta. |
| alertas.instalacion.instalacion_id | instalaciones | N:1 | Instalación afectada. |
| incidencias.alerta_id | alertas | N:1 | Alerta que derivó en la incidencia. |
| incidencias.anomalia_id | anomalias | N:1 | Trazabilidad directa (RNF-9). |
| incidencias.instalacion.instalacion_id | instalaciones | N:1 | Instalación impactada. |
| ordenes_mantenimiento.incidencia_id | incidencias | N:1 | Incidencia que se atiende. |
| ordenes_mantenimiento.instalacion.instalacion_id | instalaciones | N:1 | Lugar del trabajo. |
| ordenes_mantenimiento.tecnico.usuario_id / actividades.tecnico.usuario_id | usuarios | N:1 | Técnico de la orden y de cada actividad. |
| ordenes_mantenimiento.presupuesto.repuesto.repuesto_id | repuestos | N:1 | Repuesto cotizado o utilizado. |

#### Índices principales del modelo documental

| Colección | Índice | Uso |
|---|---|---|
| mediciones | `{ sensor_id: 1, fecha_inicio: 1 }` | Lecturas de un sensor por rango de fechas. |
| mediciones | `{ instalacion_id: 1, fecha_inicio: 1 }` | Tableros por instalación (RNF-5). |
| consumos_energia | `{ instalacion_id: 1, fecha: 1 }` (único) | Un solo documento por instalación y día. |
| instalaciones | `{ "paneles.sensores.sensor_id": 1 }` | Ubicar el panel e instalación de un sensor. |
| instalaciones | `{ ubicacion: "2dsphere" }` | Búsqueda de instalaciones por cercanía. |
| usuarios | `{ email: 1 }` (único) | Inicio de sesión (RNF-1). |
| clientes / repuestos | `{ nro_documento: 1 }` / `{ codigo_sku: 1 }` (únicos) | Evitar duplicados. |
| alertas | `{ "instalacion.instalacion_id": 1, fecha_generacion: -1 }` | Alertas recientes de una planta. |
| ordenes_mantenimiento | `{ "instalacion.instalacion_id": 1, fecha_programada: -1 }` | Historial de mantenimiento (US-15). |

#### Tipos de datos BSON utilizados

| Tipo BSON | Uso en el modelo |
|---|---|
| ObjectId | Identificadores (_id) y referencias entre documentos. |
| String | Textos, códigos y estados (por ejemplo, estado_operativo, severidad y prioridad). |
| Int / Double | Cantidades, tiempos en minutos y valores eléctricos (voltaje, corriente, potencia y temperatura). |
| Decimal128 | Montos de dinero (precios, subtotales, costos, pérdidas y tarifas), para evitar errores de redondeo. |
| Date | Fechas y marcas de tiempo (lecturas, consumos, alertas, incidencias y órdenes). |
| Object / Array | Subdocumentos y arreglos embebidos (permisos, paneles, sensores, lecturas y actividades). |

## 4.3. Scripts de creación de la base de datos

En esta sección se presentan los scripts SQL utilizados para la creación e implementación de la base de datos relacional del sistema. Estos permiten definir la estructura de las tablas, sus atributos, tipos de datos y relaciones mediante claves primarias y foráneas. Asimismo, se incluyen las instrucciones necesarias para la carga de datos, garantizando la integridad y consistencia de la información almacenada.

### 4.3.1. Scripts de creación y carga de datos de la base de datos relacional

***Scripts de creación de la datos a la base de datos en SQL Server***

```SQL server

CREATE DATABASE SolarPulseIoT
GO

USE SolarPulseIoT
GO

CREATE TABLE Actividad_mantenimiento
(
  id_actividad_manten INT           NOT NULL IDENTITY(1,1),
  descripcion_tarea   NVARCHAR(500) NOT NULL,
  tiempo_estimado_min INT           NOT NULL,
  tiempo_real_min     INT          ,
  resultado           NVARCHAR(30)  ,
  observaciones       NVARCHAR(500),
  id_orden_manten     INT           NOT NULL,
  id_tecnico          INT           NOT NULL,
  CONSTRAINT PK_Actividad_mantenimiento PRIMARY KEY (id_actividad_manten)
)
GO

EXECUTE sys.sp_addextendedproperty 'MS_Description',
  'PK, IDENTITY(1,1)', 'schema', 'dbo', 'table', 'Actividad_mantenimiento', 'column', 'id_actividad_manten'
GO

EXECUTE sys.sp_addextendedproperty 'MS_Description',
  'Exitosa | Incompleta | Requiere segunda visita', 'schema', 'dbo', 'table', 'Actividad_mantenimiento', 'column', 'resultado'
GO

CREATE TABLE Alerta
(
  id_alerta        INT           NOT NULL IDENTITY(1,1),
  fecha_generacion DATETIME2(0)  NOT NULL,
  mensaje          NVARCHAR(500) NOT NULL,
  recomendacion    NVARCHAR(300),
  canal_envio      NVARCHAR(20)   NOT NULL,
  estado           NVARCHAR(20)   NOT NULL DEFAULT N'No leida',
  id_anomalia      INT           NOT NULL,
  CONSTRAINT PK_Alerta PRIMARY KEY (id_alerta)
)
GO

EXECUTE sys.sp_addextendedproperty 'MS_Description',
  'PK, IDENTITY(1,1)', 'schema', 'dbo', 'table', 'Alerta', 'column', 'id_alerta'
GO

EXECUTE sys.sp_addextendedproperty 'MS_Description',
  'Lenguaje no técnico', 'schema', 'dbo', 'table', 'Alerta', 'column', 'mensaje'
GO

EXECUTE sys.sp_addextendedproperty 'MS_Description',
  'SMS | Correo | Webhook | Push | WhatsApp', 'schema', 'dbo', 'table', 'Alerta', 'column', 'canal_envio'
GO

EXECUTE sys.sp_addextendedproperty 'MS_Description',
  'No leida | Atendida | Silenciada', 'schema', 'dbo', 'table', 'Alerta', 'column', 'estado'
GO

CREATE TABLE Anomalia
(
  id_anomalia     INT           NOT NULL IDENTITY(1,1),
  fecha_deteccion DATETIME2(0)  NOT NULL,
  tipo_anomalia   NVARCHAR(40)   NOT NULL,
  valor_esperado  DECIMAL(10,3) NOT NULL,
  valor_leido     DECIMAL(10,3) NOT NULL,
  severidad       NVARCHAR(10)   NOT NULL,
  id_sensor_iot   INT           NOT NULL,
  CONSTRAINT PK_Anomalia PRIMARY KEY (id_anomalia)
)
GO

EXECUTE sys.sp_addextendedproperty 'MS_Description',
  'PK, IDENTITY(1,1)', 'schema', 'dbo', 'table', 'Anomalia', 'column', 'id_anomalia'
GO

EXECUTE sys.sp_addextendedproperty 'MS_Description',
  'Hotspot | Sombreado | Degradacion | Circuito abierto', 'schema', 'dbo', 'table', 'Anomalia', 'column', 'tipo_anomalia'
GO

EXECUTE sys.sp_addextendedproperty 'MS_Description',
  'Baja | Media | Alta | Critica', 'schema', 'dbo', 'table', 'Anomalia', 'column', 'severidad'
GO

CREATE TABLE Cliente
(
  id_cliente        INT           NOT NULL IDENTITY(1,1),
  razon_social      NVARCHAR(150) NOT NULL,
  tipo_documento    NVARCHAR(10)   NOT NULL DEFAULT N'RUC',
  nro_documento     NVARCHAR(15)   NOT NULL,
  direccion_fiscal  NVARCHAR(200),
  telefono_contacto NVARCHAR(15)  ,
  email_contacto    NVARCHAR(150),
  CONSTRAINT PK_Cliente PRIMARY KEY (id_cliente)
)
GO

ALTER TABLE Cliente
  ADD CONSTRAINT UQ_Cliente_nro_documento UNIQUE (nro_documento)
GO

EXECUTE sys.sp_addextendedproperty 'MS_Description',
  'PK, IDENTITY(1,1)', 'schema', 'dbo', 'table', 'Cliente', 'column', 'id_cliente'
GO

EXECUTE sys.sp_addextendedproperty 'MS_Description',
  'RUC | DNI | CE', 'schema', 'dbo', 'table', 'Cliente', 'column', 'tipo_documento'
GO

EXECUTE sys.sp_addextendedproperty 'MS_Description',
  'UNIQUE. RUC (11) o DNI (8)', 'schema', 'dbo', 'table', 'Cliente', 'column', 'nro_documento'
GO

CREATE TABLE Consumo_energia
(
  id_consumo            BIGINT        NOT NULL IDENTITY(1,1),
  fecha_hora            DATETIME2(0)  NOT NULL,
  intervalo_min         SMALLINT      NOT NULL DEFAULT 15,
  energia_consumida_kwh DECIMAL(10,4) NOT NULL,
  id_instalacion        INT           NOT NULL,
  CONSTRAINT PK_Consumo_energia PRIMARY KEY (id_consumo)
)
GO

EXECUTE sys.sp_addextendedproperty 'MS_Description',
  'PK, IDENTITY(1,1)', 'schema', 'dbo', 'table', 'Consumo_energia', 'column', 'id_consumo'
GO

EXECUTE sys.sp_addextendedproperty 'MS_Description',
  'Inicio del intervalo', 'schema', 'dbo', 'table', 'Consumo_energia', 'column', 'fecha_hora'
GO

EXECUTE sys.sp_addextendedproperty 'MS_Description',
  '15 | 30 | 60', 'schema', 'dbo', 'table', 'Consumo_energia', 'column', 'intervalo_min'
GO

CREATE TABLE Costo_mantenimiento
(
  id_costo_manten            INT           NOT NULL IDENTITY(1,1),
  costo_mano_obra            DECIMAL(12,2) NOT NULL DEFAULT 0,
  costo_materiales_repuestos DECIMAL(12,2) NOT NULL DEFAULT 0,
  costo_adicional_viaticos   DECIMAL(12,2) NOT NULL DEFAULT 0,
  moneda                     CHAR(3)       NOT NULL DEFAULT 'PEN',
  fecha_registro_costo       DATETIME2(0)  NOT NULL,
  id_orden_manten            INT           NOT NULL,
  CONSTRAINT PK_Costo_mantenimiento PRIMARY KEY (id_costo_manten)
)
GO

ALTER TABLE Costo_mantenimiento
  ADD CONSTRAINT UQ_Costo_mantenimiento_id_orden_manten UNIQUE (id_orden_manten)
GO

EXECUTE sys.sp_addextendedproperty 'MS_Description',
  'PK, IDENTITY(1,1)', 'schema', 'dbo', 'table', 'Costo_mantenimiento', 'column', 'id_costo_manten'
GO

EXECUTE sys.sp_addextendedproperty 'MS_Description',
  'UNIQUE (1 liquidación por orden)', 'schema', 'dbo', 'table', 'Costo_mantenimiento', 'column', 'id_orden_manten'
GO

CREATE TABLE Detalle_presupuesto
(
  id_detalle_presupuesto INT           NOT NULL IDENTITY(1,1),
  cantidad               DECIMAL(10,2) NOT NULL,
  precio_unitario        DECIMAL(10,2) NOT NULL,
  id_orden_manten        INT           NOT NULL,
  id_repuesto            INT           NOT NULL,
  CONSTRAINT PK_Detalle_presupuesto PRIMARY KEY (id_detalle_presupuesto)
)
GO

ALTER TABLE Detalle_presupuesto
  ADD CONSTRAINT UQ_Detalle_presupuesto_orden_repuesto UNIQUE (id_orden_manten, id_repuesto)
GO

EXECUTE sys.sp_addextendedproperty 'MS_Description',
  'PK, IDENTITY(1,1)', 'schema', 'dbo', 'table', 'Detalle_presupuesto', 'column', 'id_detalle_presupuesto'
GO

EXECUTE sys.sp_addextendedproperty 'MS_Description',
  'Precio pactado en la orden (histórico)', 'schema', 'dbo', 'table', 'Detalle_presupuesto', 'column', 'precio_unitario'
GO

EXECUTE sys.sp_addextendedproperty 'MS_Description',
  'UNIQUE', 'schema', 'dbo', 'table', 'Detalle_presupuesto', 'column', 'id_orden_manten'
GO

EXECUTE sys.sp_addextendedproperty 'MS_Description',
  'UNIQUE', 'schema', 'dbo', 'table', 'Detalle_presupuesto', 'column', 'id_repuesto'
GO

CREATE TABLE Distribuidora
(
  id_distribuidora INT          NOT NULL IDENTITY(1,1),
  nombre           NVARCHAR(50) NOT NULL,
  CONSTRAINT PK_Distribuidora PRIMARY KEY (id_distribuidora)
)
GO

ALTER TABLE Distribuidora
  ADD CONSTRAINT UQ_Distribuidora_nombre UNIQUE (nombre)
GO

EXECUTE sys.sp_addextendedproperty 'MS_Description',
  'PK, IDENTITY(1,1)', 'schema', 'dbo', 'table', 'Distribuidora', 'column', 'id_distribuidora'
GO

EXECUTE sys.sp_addextendedproperty 'MS_Description',
  'UNIQUE.}', 'schema', 'dbo', 'table', 'Distribuidora', 'column', 'nombre'
GO

CREATE TABLE Especialidad
(
  id_especialidad INT           NOT NULL IDENTITY(1,1),
  nombre          NVARCHAR(100) NOT NULL,
  CONSTRAINT PK_Especialidad PRIMARY KEY (id_especialidad)
)
GO

ALTER TABLE Especialidad
  ADD CONSTRAINT UQ_Especialidad_nombre UNIQUE (nombre)
GO

EXECUTE sys.sp_addextendedproperty 'MS_Description',
  'PK, IDENTITY(1,1)', 'schema', 'dbo', 'table', 'Especialidad', 'column', 'id_especialidad'
GO

EXECUTE sys.sp_addextendedproperty 'MS_Description',
  'UNIQUE.', 'schema', 'dbo', 'table', 'Especialidad', 'column', 'nombre'
GO

CREATE TABLE Factor_emision
(
  id_factor_emision INT           NOT NULL IDENTITY(1,1),
  nombre_red        NVARCHAR(100) NOT NULL,
  kg_co2_kwh        DECIMAL(6,4)  NOT NULL,
  anio_vigencia     SMALLINT      NOT NULL,
  CONSTRAINT PK_Factor_emision PRIMARY KEY (id_factor_emision)
)
GO

ALTER TABLE Factor_emision
  ADD CONSTRAINT UQ_Factor_emision_nombre_red UNIQUE (nombre_red)
GO

EXECUTE sys.sp_addextendedproperty 'MS_Description',
  'PK, IDENTITY(1,1)', 'schema', 'dbo', 'table', 'Factor_emision', 'column', 'id_factor_emision'
GO

EXECUTE sys.sp_addextendedproperty 'MS_Description',
  'UNIQUE', 'schema', 'dbo', 'table', 'Factor_emision', 'column', 'nombre_red'
GO

EXECUTE sys.sp_addextendedproperty 'MS_Description',
  'kg CO2 por kWh', 'schema', 'dbo', 'table', 'Factor_emision', 'column', 'kg_co2_kwh'
GO

CREATE TABLE Incidencia
(
  id_incidencia         INT           NOT NULL IDENTITY(1,1),
  titulo                NVARCHAR(100) NOT NULL,
  descripcion_detallada NVARCHAR(150),
  prioridad             NVARCHAR(10)   NOT NULL DEFAULT N'Media',
  estado                NVARCHAR(20)   NOT NULL DEFAULT N'Abierta',
  fecha_apertura        DATETIME2(0)  NOT NULL,
  fecha_cierre          DATETIME2(0) ,
  tiempo_inactivo_min   INT          ,
  perdida_estimada_pen  DECIMAL(12,2),
  id_alerta             INT           NOT NULL,
  CONSTRAINT PK_Incidencia PRIMARY KEY (id_incidencia)
)
GO

EXECUTE sys.sp_addextendedproperty 'MS_Description',
  'PK, IDENTITY(1,1)', 'schema', 'dbo', 'table', 'Incidencia', 'column', 'id_incidencia'
GO

EXECUTE sys.sp_addextendedproperty 'MS_Description',
  'Baja | Media | Alta | Urgente', 'schema', 'dbo', 'table', 'Incidencia', 'column', 'prioridad'
GO

EXECUTE sys.sp_addextendedproperty 'MS_Description',
  'Abierta | En diagnostico | En mantenimiento | Resuelta | Cerrada', 'schema', 'dbo', 'table', 'Incidencia', 'column', 'estado'
GO

EXECUTE sys.sp_addextendedproperty 'MS_Description',
  'NULL mientras esté abierta', 'schema', 'dbo', 'table', 'Incidencia', 'column', 'fecha_cierre'
GO

EXECUTE sys.sp_addextendedproperty 'MS_Description',
  'Pérdida económica estimada en soles', 'schema', 'dbo', 'table', 'Incidencia', 'column', 'perdida_estimada_pen'
GO

CREATE TABLE Instalacion
(
  id_instalacion         INT           NOT NULL IDENTITY(1,1),
  nombre                 NVARCHAR(100) NOT NULL,
  ubicacion_lat          DECIMAL(10,7) NOT NULL,
  ubicacion_long         DECIMAL(10,7) NOT NULL,
  direccion              NVARCHAR(250),
  capacidad_nominal_kw   DECIMAL(10,2) NOT NULL,
  fecha_puesta_marcha    DATE          NOT NULL,
  estado_operativo       NVARCHAR(30)   NOT NULL DEFAULT N'Operativa',
  id_cliente             INT           NOT NULL,
  id_tarifa              INT          ,
  potencia_contratada_kw DECIMAL(8,2) ,
  id_factor_emision      INT          ,
  CONSTRAINT PK_Instalacion PRIMARY KEY (id_instalacion)
)
GO

EXECUTE sys.sp_addextendedproperty 'MS_Description',
  'PK, IDENTITY(1,1)', 'schema', 'dbo', 'table', 'Instalacion', 'column', 'id_instalacion'
GO

EXECUTE sys.sp_addextendedproperty 'MS_Description',
  'kWp', 'schema', 'dbo', 'table', 'Instalacion', 'column', 'capacidad_nominal_kw'
GO

EXECUTE sys.sp_addextendedproperty 'MS_Description',
  'Operativa | En mantenimiento parcial | Fuera de servicio', 'schema', 'dbo', 'table', 'Instalacion', 'column', 'estado_operativo'
GO

EXECUTE sys.sp_addextendedproperty 'MS_Description',
  'Del contrato con la distribuidora', 'schema', 'dbo', 'table', 'Instalacion', 'column', 'potencia_contratada_kw'
GO

CREATE TABLE Medicion
(
  id_medicion         BIGINT       NOT NULL IDENTITY(1,1),
  timestamp_registro  DATETIME2(3) NOT NULL,
  voltaje_v           DECIMAL(8,3) NOT NULL,
  corriente_a         DECIMAL(8,3) NOT NULL,
  temperatura_celda_c DECIMAL(5,2),
  irradiancia_w_m2    DECIMAL(7,2),
  id_sensor_iot       INT          NOT NULL,
  CONSTRAINT PK_Medicion PRIMARY KEY (id_medicion)
)
GO

EXECUTE sys.sp_addextendedproperty 'MS_Description',
  'PK, IDENTITY(1,1)', 'schema', 'dbo', 'table', 'Medicion', 'column', 'id_medicion'
GO

CREATE TABLE Modelo_panel
(
  id_modelo_panel    INT          NOT NULL IDENTITY(1,1),
  marca              NVARCHAR(50) NOT NULL,
  modelo             NVARCHAR(50) NOT NULL,
  potencia_nominal_w DECIMAL(8,2) NOT NULL,
  CONSTRAINT PK_Modelo_panel PRIMARY KEY (id_modelo_panel)
)
GO

ALTER TABLE Modelo_panel
  ADD CONSTRAINT UQ_Modelo_panel_marca_modelo UNIQUE (marca, modelo)
GO

EXECUTE sys.sp_addextendedproperty 'MS_Description',
  'PK, IDENTITY(1,1)', 'schema', 'dbo', 'table', 'Modelo_panel', 'column', 'id_modelo_panel'
GO

EXECUTE sys.sp_addextendedproperty 'MS_Description',
  'UNIQUE junto con modelo', 'schema', 'dbo', 'table', 'Modelo_panel', 'column', 'marca'
GO

EXECUTE sys.sp_addextendedproperty 'MS_Description',
  'UNIQUE junto con marca', 'schema', 'dbo', 'table', 'Modelo_panel', 'column', 'modelo'
GO

EXECUTE sys.sp_addextendedproperty 'MS_Description',
  'Wp de fábrica', 'schema', 'dbo', 'table', 'Modelo_panel', 'column', 'potencia_nominal_w'
GO

CREATE TABLE Orden_mantenimiento
(
  id_orden_manten    INT         NOT NULL IDENTITY(1,1),
  tipo_mantenimiento NVARCHAR(20) NOT NULL,
  fecha_programada   DATE        NOT NULL,
  fecha_ejecucion    DATE       ,
  estado             NVARCHAR(20) NOT NULL DEFAULT N'Pendiente',
  id_incidencia      INT         NOT NULL,
  id_tecnico         INT         NOT NULL,
  CONSTRAINT PK_Orden_mantenimiento PRIMARY KEY (id_orden_manten)
)
GO

EXECUTE sys.sp_addextendedproperty 'MS_Description',
  'PK, IDENTITY(1,1)', 'schema', 'dbo', 'table', 'Orden_mantenimiento', 'column', 'id_orden_manten'
GO

EXECUTE sys.sp_addextendedproperty 'MS_Description',
  'Preventivo | Correctivo | Predictivo | Limpieza', 'schema', 'dbo', 'table', 'Orden_mantenimiento', 'column', 'tipo_mantenimiento'
GO

EXECUTE sys.sp_addextendedproperty 'MS_Description',
  'NULL hasta ejecutarse', 'schema', 'dbo', 'table', 'Orden_mantenimiento', 'column', 'fecha_ejecucion'
GO

EXECUTE sys.sp_addextendedproperty 'MS_Description',
  'Pendiente | Asignada | En progreso | Completada | Cancelada', 'schema', 'dbo', 'table', 'Orden_mantenimiento', 'column', 'estado'
GO

CREATE TABLE Panel_Solar
(
  id_panel_solar     INT          NOT NULL IDENTITY(1,1),
  codigo_serie       NVARCHAR(50)  NOT NULL,
  angulo_inclinacion DECIMAL(5,2) NOT NULL,
  orientacion        NVARCHAR(10) ,
  estado             NVARCHAR(20)  NOT NULL DEFAULT N'Optimo',
  id_instalacion     INT          NOT NULL,
  id_modelo_panel    INT          NOT NULL,
  CONSTRAINT PK_Panel_Solar PRIMARY KEY (id_panel_solar)
)
GO

ALTER TABLE Panel_Solar
  ADD CONSTRAINT UQ_Panel_Solar_codigo_serie UNIQUE (codigo_serie)
GO

EXECUTE sys.sp_addextendedproperty 'MS_Description',
  'PK, IDENTITY(1,1)', 'schema', 'dbo', 'table', 'Panel_Solar', 'column', 'id_panel_solar'
GO

EXECUTE sys.sp_addextendedproperty 'MS_Description',
  'UNIQUE', 'schema', 'dbo', 'table', 'Panel_Solar', 'column', 'codigo_serie'
GO

EXECUTE sys.sp_addextendedproperty 'MS_Description',
  'Grados', 'schema', 'dbo', 'table', 'Panel_Solar', 'column', 'angulo_inclinacion'
GO

EXECUTE sys.sp_addextendedproperty 'MS_Description',
  'Norte | Sur | Este | Oeste', 'schema', 'dbo', 'table', 'Panel_Solar', 'column', 'orientacion'
GO

EXECUTE sys.sp_addextendedproperty 'MS_Description',
  'Optimo | Degradado | Danado | Desconectado', 'schema', 'dbo', 'table', 'Panel_Solar', 'column', 'estado'
GO

CREATE TABLE Permiso
(
  id_permiso  INT           NOT NULL IDENTITY(1,1),
  codigo      NVARCHAR(50)   NOT NULL,
  descripcion NVARCHAR(200),
  CONSTRAINT PK_Permiso PRIMARY KEY (id_permiso)
)
GO

ALTER TABLE Permiso
  ADD CONSTRAINT UQ_Permiso_codigo UNIQUE (codigo)
GO

EXECUTE sys.sp_addextendedproperty 'MS_Description',
  'PK, IDENTITY(1,1)', 'schema', 'dbo', 'table', 'Permiso', 'column', 'id_permiso'
GO

EXECUTE sys.sp_addextendedproperty 'MS_Description',
  'UNIQUE', 'schema', 'dbo', 'table', 'Permiso', 'column', 'codigo'
GO

CREATE TABLE Repuesto
(
  id_repuesto             INT           NOT NULL IDENTITY(1,1),
  codigo_sku              NVARCHAR(50)   NOT NULL,
  nombre                  NVARCHAR(100) NOT NULL,
  stock_actual            INT           NOT NULL DEFAULT 0,
  costo_unitario_estandar DECIMAL(10,2) NOT NULL,
  CONSTRAINT PK_Repuesto PRIMARY KEY (id_repuesto)
)
GO

ALTER TABLE Repuesto
  ADD CONSTRAINT UQ_Repuesto_codigo_sku UNIQUE (codigo_sku)
GO

EXECUTE sys.sp_addextendedproperty 'MS_Description',
  'PK, IDENTITY(1,1)', 'schema', 'dbo', 'table', 'Repuesto', 'column', 'id_repuesto'
GO

EXECUTE sys.sp_addextendedproperty 'MS_Description',
  'UNIQUE', 'schema', 'dbo', 'table', 'Repuesto', 'column', 'codigo_sku'
GO

CREATE TABLE Rol
(
  id_rol      INT           NOT NULL IDENTITY(1,1),
  nombre_rol  NVARCHAR(50)   NOT NULL,
  descripcion NVARCHAR(200),
  CONSTRAINT PK_Rol PRIMARY KEY (id_rol)
)
GO

ALTER TABLE Rol
  ADD CONSTRAINT UQ_Rol_nombre_rol UNIQUE (nombre_rol)
GO

EXECUTE sys.sp_addextendedproperty 'MS_Description',
  'PK, IDENTITY(1,1)', 'schema', 'dbo', 'table', 'Rol', 'column', 'id_rol'
GO

EXECUTE sys.sp_addextendedproperty 'MS_Description',
  'UNIQUE', 'schema', 'dbo', 'table', 'Rol', 'column', 'nombre_rol'
GO

CREATE TABLE Rol_Permiso
(
  id_rol     INT NOT NULL,
  id_permiso INT NOT NULL,
  CONSTRAINT PK_Rol_Permiso PRIMARY KEY (id_rol, id_permiso)
)
GO

EXECUTE sys.sp_addextendedproperty 'MS_Description',
  'PK compuesta, FK', 'schema', 'dbo', 'table', 'Rol_Permiso', 'column', 'id_rol'
GO

EXECUTE sys.sp_addextendedproperty 'MS_Description',
  'PK compuesta, FK', 'schema', 'dbo', 'table', 'Rol_Permiso', 'column', 'id_permiso'
GO

CREATE TABLE Sensor_iot
(
  id_sensor_iot           INT         NOT NULL IDENTITY(1,1),
  identificador_hardware  NVARCHAR(50) NOT NULL,
  mac_address             NVARCHAR(17) NOT NULL,
  tipo_sensor             NVARCHAR(30) NOT NULL,
  frecuencia_muestreo_seg INT         NOT NULL,
  estado_conexion         NVARCHAR(20) NOT NULL DEFAULT N'Online',
  id_panel_solar          INT         NOT NULL,
  CONSTRAINT PK_Sensor_iot PRIMARY KEY (id_sensor_iot)
)
GO

ALTER TABLE Sensor_iot
  ADD CONSTRAINT UQ_Sensor_iot_identificador_hardware UNIQUE (identificador_hardware)
GO

ALTER TABLE Sensor_iot
  ADD CONSTRAINT UQ_Sensor_iot_mac_address UNIQUE (mac_address)
GO

EXECUTE sys.sp_addextendedproperty 'MS_Description',
  'PK, IDENTITY(1,1)', 'schema', 'dbo', 'table', 'Sensor_iot', 'column', 'id_sensor_iot'
GO

EXECUTE sys.sp_addextendedproperty 'MS_Description',
  'UNIQUE', 'schema', 'dbo', 'table', 'Sensor_iot', 'column', 'identificador_hardware'
GO

EXECUTE sys.sp_addextendedproperty 'MS_Description',
  'UNIQUE', 'schema', 'dbo', 'table', 'Sensor_iot', 'column', 'mac_address'
GO

EXECUTE sys.sp_addextendedproperty 'MS_Description',
  'Online | Offline | Bateria baja', 'schema', 'dbo', 'table', 'Sensor_iot', 'column', 'estado_conexion'
GO

CREATE TABLE Tarifa_electrica
(
  id_tarifa        INT          NOT NULL IDENTITY(1,1),
  tipo_tarifa      NVARCHAR(10)  NOT NULL,
  costo_kwh        DECIMAL(8,4) NOT NULL,
  moneda           CHAR(3)      NOT NULL DEFAULT 'PEN',
  id_distribuidora INT          NOT NULL,
  CONSTRAINT PK_Tarifa_electrica PRIMARY KEY (id_tarifa)
)
GO

ALTER TABLE Tarifa_electrica
  ADD CONSTRAINT UQ_Tarifa_electrica_tipo_distribuidora UNIQUE (tipo_tarifa, id_distribuidora)
GO

EXECUTE sys.sp_addextendedproperty 'MS_Description',
  'PK, IDENTITY(1,1)', 'schema', 'dbo', 'table', 'Tarifa_electrica', 'column', 'id_tarifa'
GO

EXECUTE sys.sp_addextendedproperty 'MS_Description',
  'BT5A | BT5B | ... (UNIQUE con id_distribuidora)', 'schema', 'dbo', 'table', 'Tarifa_electrica', 'column', 'tipo_tarifa'
GO

EXECUTE sys.sp_addextendedproperty 'MS_Description',
  'Costo por kWh', 'schema', 'dbo', 'table', 'Tarifa_electrica', 'column', 'costo_kwh'
GO

EXECUTE sys.sp_addextendedproperty 'MS_Description',
  'UNIQUE', 'schema', 'dbo', 'table', 'Tarifa_electrica', 'column', 'id_distribuidora'
GO

CREATE TABLE Tecnico
(
  id_tecnico            INT          NOT NULL IDENTITY(1,1),
  codigo_empleado       NVARCHAR(20)  NOT NULL,
  disponibilidad        NVARCHAR(20)  NOT NULL DEFAULT N'Disponible',
  calificacion_promedio DECIMAL(3,2),
  id_usuario            INT          NOT NULL,
  CONSTRAINT PK_Tecnico PRIMARY KEY (id_tecnico)
)
GO

ALTER TABLE Tecnico
  ADD CONSTRAINT UQ_Tecnico_codigo_empleado UNIQUE (codigo_empleado)
GO

ALTER TABLE Tecnico
  ADD CONSTRAINT UQ_Tecnico_id_usuario UNIQUE (id_usuario)
GO

EXECUTE sys.sp_addextendedproperty 'MS_Description',
  'PK, IDENTITY(1,1)', 'schema', 'dbo', 'table', 'Tecnico', 'column', 'id_tecnico'
GO

EXECUTE sys.sp_addextendedproperty 'MS_Description',
  'UNIQUE', 'schema', 'dbo', 'table', 'Tecnico', 'column', 'codigo_empleado'
GO

EXECUTE sys.sp_addextendedproperty 'MS_Description',
  'Disponible | En ruta | En servicio | De baja', 'schema', 'dbo', 'table', 'Tecnico', 'column', 'disponibilidad'
GO

EXECUTE sys.sp_addextendedproperty 'MS_Description',
  '0.00 - 5.00', 'schema', 'dbo', 'table', 'Tecnico', 'column', 'calificacion_promedio'
GO

EXECUTE sys.sp_addextendedproperty 'MS_Description',
  'UNIQUE (relación 1:1)', 'schema', 'dbo', 'table', 'Tecnico', 'column', 'id_usuario'
GO

CREATE TABLE Tecnico_Especialidad
(
  id_tecnico      INT NOT NULL,
  id_especialidad INT NOT NULL,
  CONSTRAINT PK_Tecnico_Especialidad PRIMARY KEY (id_tecnico, id_especialidad)
)
GO

EXECUTE sys.sp_addextendedproperty 'MS_Description',
  'PK compuesta, FK', 'schema', 'dbo', 'table', 'Tecnico_Especialidad', 'column', 'id_tecnico'
GO

EXECUTE sys.sp_addextendedproperty 'MS_Description',
  'PK compuesta, FK', 'schema', 'dbo', 'table', 'Tecnico_Especialidad', 'column', 'id_especialidad'
GO

CREATE TABLE Usuario
(
  id_usuario        INT           NOT NULL IDENTITY(1,1),
  nombre_completo   NVARCHAR(100) NOT NULL,
  email             NVARCHAR(150) NOT NULL,
  password_hash     NVARCHAR(255)  NOT NULL,
  telefono          NVARCHAR(15)  ,
  estado            NVARCHAR(15)  NOT NULL CONSTRAINT DF_Usuario_estado DEFAULT N'Activo',
  intentos_fallidos INT           NOT NULL DEFAULT 0,
  id_rol            INT           NOT NULL,
  id_cliente        INT           NOT NULL,
  CONSTRAINT PK_Usuario PRIMARY KEY (id_usuario)
)
GO

ALTER TABLE Usuario
  ADD CONSTRAINT UQ_Usuario_email UNIQUE (email)
GO

EXECUTE sys.sp_addextendedproperty 'MS_Description',
  'PK, IDENTITY(1,1)', 'schema', 'dbo', 'table', 'Usuario', 'column', 'id_usuario'
GO

EXECUTE sys.sp_addextendedproperty 'MS_Description',
  'UNIQUE (login)', 'schema', 'dbo', 'table', 'Usuario', 'column', 'email'
GO

EXECUTE sys.sp_addextendedproperty 'MS_Description',
  'Activo | Suspendido | Inactivo', 'schema', 'dbo', 'table', 'Usuario', 'column', 'estado'
GO

ALTER TABLE Usuario
  ADD CONSTRAINT FK_Rol_TO_Usuario
    FOREIGN KEY (id_rol)
    REFERENCES Rol (id_rol)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION
GO

ALTER TABLE Instalacion
  ADD CONSTRAINT FK_Cliente_TO_Instalacion
    FOREIGN KEY (id_cliente)
    REFERENCES Cliente (id_cliente)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION
GO

ALTER TABLE Panel_Solar
  ADD CONSTRAINT FK_Instalacion_TO_Panel_Solar
    FOREIGN KEY (id_instalacion)
    REFERENCES Instalacion (id_instalacion)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION
GO

ALTER TABLE Medicion
  ADD CONSTRAINT FK_Sensor_iot_TO_Medicion
    FOREIGN KEY (id_sensor_iot)
    REFERENCES Sensor_iot (id_sensor_iot)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION
GO

ALTER TABLE Alerta
  ADD CONSTRAINT FK_Anomalia_TO_Alerta
    FOREIGN KEY (id_anomalia)
    REFERENCES Anomalia (id_anomalia)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION
GO

ALTER TABLE Incidencia
  ADD CONSTRAINT FK_Alerta_TO_Incidencia
    FOREIGN KEY (id_alerta)
    REFERENCES Alerta (id_alerta)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION
GO

ALTER TABLE Orden_mantenimiento
  ADD CONSTRAINT FK_Incidencia_TO_Orden_mantenimiento
    FOREIGN KEY (id_incidencia)
    REFERENCES Incidencia (id_incidencia)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION
GO

ALTER TABLE Tecnico
  ADD CONSTRAINT FK_Usuario_TO_Tecnico
    FOREIGN KEY (id_usuario)
    REFERENCES Usuario (id_usuario)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION
GO

ALTER TABLE Actividad_mantenimiento
  ADD CONSTRAINT FK_Orden_mantenimiento_TO_Actividad_mantenimiento
    FOREIGN KEY (id_orden_manten)
    REFERENCES Orden_mantenimiento (id_orden_manten)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION
GO

ALTER TABLE Actividad_mantenimiento
  ADD CONSTRAINT FK_Tecnico_TO_Actividad_mantenimiento
    FOREIGN KEY (id_tecnico)
    REFERENCES Tecnico (id_tecnico)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION
GO

ALTER TABLE Costo_mantenimiento
  ADD CONSTRAINT FK_Orden_mantenimiento_TO_Costo_mantenimiento
    FOREIGN KEY (id_orden_manten)
    REFERENCES Orden_mantenimiento (id_orden_manten)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION
GO

ALTER TABLE Detalle_presupuesto
  ADD CONSTRAINT FK_Orden_mantenimiento_TO_Detalle_presupuesto
    FOREIGN KEY (id_orden_manten)
    REFERENCES Orden_mantenimiento (id_orden_manten)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION
GO

ALTER TABLE Detalle_presupuesto
  ADD CONSTRAINT FK_Repuesto_TO_Detalle_presupuesto
    FOREIGN KEY (id_repuesto)
    REFERENCES Repuesto (id_repuesto)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION
GO

ALTER TABLE Sensor_iot
  ADD CONSTRAINT FK_Panel_Solar_TO_Sensor_iot
    FOREIGN KEY (id_panel_solar)
    REFERENCES Panel_Solar (id_panel_solar)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION
GO

ALTER TABLE Usuario
  ADD CONSTRAINT FK_Cliente_TO_Usuario
    FOREIGN KEY (id_cliente)
    REFERENCES Cliente (id_cliente)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION
GO

ALTER TABLE Instalacion
  ADD CONSTRAINT FK_Tarifa_electrica_TO_Instalacion
    FOREIGN KEY (id_tarifa)
    REFERENCES Tarifa_electrica (id_tarifa)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION
GO

ALTER TABLE Consumo_energia
  ADD CONSTRAINT FK_Instalacion_TO_Consumo_energia
    FOREIGN KEY (id_instalacion)
    REFERENCES Instalacion (id_instalacion)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION
GO

ALTER TABLE Anomalia
  ADD CONSTRAINT FK_Sensor_iot_TO_Anomalia
    FOREIGN KEY (id_sensor_iot)
    REFERENCES Sensor_iot (id_sensor_iot)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION
GO

ALTER TABLE Orden_mantenimiento
  ADD CONSTRAINT FK_Tecnico_TO_Orden_mantenimiento
    FOREIGN KEY (id_tecnico)
    REFERENCES Tecnico (id_tecnico)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION
GO

ALTER TABLE Rol_Permiso
  ADD CONSTRAINT FK_Rol_TO_Rol_Permiso
    FOREIGN KEY (id_rol)
    REFERENCES Rol (id_rol)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION
GO

ALTER TABLE Rol_Permiso
  ADD CONSTRAINT FK_Permiso_TO_Rol_Permiso
    FOREIGN KEY (id_permiso)
    REFERENCES Permiso (id_permiso)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION
GO

ALTER TABLE Tecnico_Especialidad
  ADD CONSTRAINT FK_Tecnico_TO_Tecnico_Especialidad
    FOREIGN KEY (id_tecnico)
    REFERENCES Tecnico (id_tecnico)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION
GO

ALTER TABLE Tecnico_Especialidad
  ADD CONSTRAINT FK_Especialidad_TO_Tecnico_Especialidad
    FOREIGN KEY (id_especialidad)
    REFERENCES Especialidad (id_especialidad)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION
GO

ALTER TABLE Panel_Solar
  ADD CONSTRAINT FK_Modelo_panel_TO_Panel_Solar
    FOREIGN KEY (id_modelo_panel)
    REFERENCES Modelo_panel (id_modelo_panel)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION
GO

ALTER TABLE Tarifa_electrica
  ADD CONSTRAINT FK_Distribuidora_TO_Tarifa_electrica
    FOREIGN KEY (id_distribuidora)
    REFERENCES Distribuidora (id_distribuidora)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION
GO

ALTER TABLE Instalacion
  ADD CONSTRAINT FK_Factor_emision_TO_Instalacion
    FOREIGN KEY (id_factor_emision)
    REFERENCES Factor_emision (id_factor_emision)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION
GO


/* ============================================================
   RESTRICCIONES CHECK
   Validan dominios y rangos documentados en el modelo.
   ============================================================ */

ALTER TABLE Actividad_mantenimiento ADD
    CONSTRAINT CK_Actividad_tiempos CHECK
      (tiempo_estimado_min >= 0 AND (tiempo_real_min IS NULL OR tiempo_real_min >= 0)),
    CONSTRAINT CK_Actividad_resultado CHECK
      (resultado IS NULL OR resultado IN (N'Exitosa', N'Incompleta', N'Requiere segunda visita'));
GO

ALTER TABLE Alerta ADD
    CONSTRAINT CK_Alerta_canal CHECK
      (canal_envio IN (N'SMS', N'Correo', N'Webhook', N'Push', N'WhatsApp')),
    CONSTRAINT CK_Alerta_estado CHECK
      (estado IN (N'No leida', N'Atendida', N'Silenciada'));
GO

ALTER TABLE Anomalia ADD
    CONSTRAINT CK_Anomalia_tipo CHECK
      (tipo_anomalia IN (N'Hotspot', N'Sombreado', N'Degradacion', N'Circuito abierto')),
    CONSTRAINT CK_Anomalia_severidad CHECK
      (severidad IN (N'Baja', N'Media', N'Alta', N'Critica'));
GO

ALTER TABLE Cliente ADD
    CONSTRAINT CK_Cliente_tipo_documento CHECK
      (tipo_documento IN (N'RUC', N'DNI', N'CE'));
GO

ALTER TABLE Consumo_energia ADD
    CONSTRAINT CK_Consumo_intervalo CHECK (intervalo_min IN (15, 30, 60)),
    CONSTRAINT CK_Consumo_energia CHECK (energia_consumida_kwh >= 0);
GO

ALTER TABLE Costo_mantenimiento ADD
    CONSTRAINT CK_Costo_mantenimiento_valores CHECK
      (costo_mano_obra >= 0 AND costo_materiales_repuestos >= 0
       AND costo_adicional_viaticos >= 0);
GO

ALTER TABLE Detalle_presupuesto ADD
    CONSTRAINT CK_Detalle_presupuesto_valores CHECK
      (cantidad > 0 AND precio_unitario >= 0);
GO

ALTER TABLE Factor_emision ADD
    CONSTRAINT CK_Factor_emision_valores CHECK
      (kg_co2_kwh >= 0 AND anio_vigencia >= 2000);
GO

ALTER TABLE Incidencia ADD
    CONSTRAINT CK_Incidencia_prioridad CHECK
      (prioridad IN (N'Baja', N'Media', N'Alta', N'Urgente')),
    CONSTRAINT CK_Incidencia_estado CHECK
      (estado IN (N'Abierta', N'En diagnostico', N'En mantenimiento', N'Resuelta', N'Cerrada')),
    CONSTRAINT CK_Incidencia_fechas CHECK
      (fecha_cierre IS NULL OR fecha_cierre >= fecha_apertura),
    CONSTRAINT CK_Incidencia_tiempos_perdida CHECK
      ((tiempo_inactivo_min IS NULL OR tiempo_inactivo_min >= 0)
       AND (perdida_estimada_pen IS NULL OR perdida_estimada_pen >= 0));
GO

ALTER TABLE Instalacion ADD
    CONSTRAINT CK_Instalacion_latitud CHECK (ubicacion_lat BETWEEN -90 AND 90),
    CONSTRAINT CK_Instalacion_longitud CHECK (ubicacion_long BETWEEN -180 AND 180),
    CONSTRAINT CK_Instalacion_capacidad CHECK (capacidad_nominal_kw > 0),
    CONSTRAINT CK_Instalacion_potencia_contratada CHECK
      (potencia_contratada_kw IS NULL OR potencia_contratada_kw > 0),
    CONSTRAINT CK_Instalacion_estado CHECK
      (estado_operativo IN (N'Operativa', N'En mantenimiento parcial', N'Fuera de servicio'));
GO

ALTER TABLE Medicion ADD
    CONSTRAINT CK_Medicion_valores CHECK
      (voltaje_v >= 0 AND corriente_a >= 0
       AND (irradiancia_w_m2 IS NULL OR irradiancia_w_m2 >= 0));
GO

ALTER TABLE Modelo_panel ADD
    CONSTRAINT CK_Modelo_panel_potencia CHECK (potencia_nominal_w > 0);
GO

ALTER TABLE Orden_mantenimiento ADD
    CONSTRAINT CK_Orden_tipo CHECK
      (tipo_mantenimiento IN (N'Preventivo', N'Correctivo', N'Predictivo', N'Limpieza')),
    CONSTRAINT CK_Orden_estado CHECK
      (estado IN (N'Pendiente', N'Asignada', N'En progreso', N'Completada', N'Cancelada'));
GO

ALTER TABLE Panel_Solar ADD
    CONSTRAINT CK_Panel_angulo CHECK (angulo_inclinacion BETWEEN 0 AND 90),
    CONSTRAINT CK_Panel_orientacion CHECK
      (orientacion IS NULL OR orientacion IN (N'Norte', N'Sur', N'Este', N'Oeste')),
    CONSTRAINT CK_Panel_estado CHECK
      (estado IN (N'Optimo', N'Degradado', N'Danado', N'Desconectado'));
GO

ALTER TABLE Repuesto ADD
    CONSTRAINT CK_Repuesto_stock CHECK (stock_actual >= 0),
    CONSTRAINT CK_Repuesto_costo CHECK (costo_unitario_estandar >= 0);
GO

ALTER TABLE Sensor_iot ADD
    CONSTRAINT CK_Sensor_frecuencia CHECK (frecuencia_muestreo_seg > 0),
    CONSTRAINT CK_Sensor_estado CHECK
      (estado_conexion IN (N'Online', N'Offline', N'Bateria baja'));
GO

ALTER TABLE Tarifa_electrica ADD
    CONSTRAINT CK_Tarifa_costo CHECK (costo_kwh >= 0);
GO

ALTER TABLE Tecnico ADD
    CONSTRAINT CK_Tecnico_calificacion CHECK
      (calificacion_promedio IS NULL OR calificacion_promedio BETWEEN 0 AND 5),
    CONSTRAINT CK_Tecnico_disponibilidad CHECK
      (disponibilidad IN (N'Disponible', N'En ruta', N'En servicio', N'De baja'));
GO

ALTER TABLE Usuario ADD
    CONSTRAINT CK_Usuario_estado CHECK
      (estado IN (N'Activo', N'Suspendido', N'Inactivo')),
    CONSTRAINT CK_Usuario_intentos CHECK (intentos_fallidos >= 0);
GO

CREATE VIEW vw_Incidencia_Instalacion
AS
SELECT 
    inc.id_incidencia,
    inc.titulo,
    inc.prioridad,
    inc.estado AS estado_incidencia,
    inc.fecha_apertura,
    inc.fecha_cierre,
    inc.tiempo_inactivo_min,
    inc.perdida_estimada_pen,
    al.id_alerta,
    an.id_anomalia,
    s.id_sensor_iot,
    p.id_panel_solar,
    inst.id_instalacion,
    inst.nombre AS nombre_instalacion
FROM Incidencia inc
INNER JOIN Alerta al ON inc.id_alerta = al.id_alerta
INNER JOIN Anomalia an ON al.id_anomalia = an.id_anomalia
INNER JOIN Sensor_iot s ON an.id_sensor_iot = s.id_sensor_iot
INNER JOIN Panel_Solar p ON s.id_panel_solar = p.id_panel_solar
INNER JOIN Instalacion inst ON p.id_instalacion = inst.id_instalacion;
GO
```

***Scripts de carga de datos a la base de datos con respecto a las entrevistas realizadas***

```SQL Server

==============================================================
-- SCRIPT DE INSERCIÓN DIRECTA (SIN IDENTITY Y SIN VARIABLES) - SOLARPULSE
==============================================================

-- 1. Distribuidora eléctrica
INSERT INTO Distribuidora (nombre) VALUES 
(N'Luz del Sur S.A.A.'),
(N'Enel Distribución Perú');
GO

-- 2. Factor de emisión
INSERT INTO Factor_emision (nombre_red, kg_co2_kwh, anio_vigencia) VALUES 
(N'SEIN - Sistema Eléctrico Interconectado Nacional (Costa/Centro)', 0.2350, 2026);
GO

-- 3. Tarifa eléctrica
INSERT INTO Tarifa_electrica (tipo_tarifa, costo_kwh, moneda, id_distribuidora) VALUES 
('BT5A', 0.7250, 'PEN', (SELECT id_distribuidora FROM Distribuidora WHERE nombre = N'Luz del Sur S.A.A.')),
('BT5B', 0.6800, 'PEN', (SELECT id_distribuidora FROM Distribuidora WHERE nombre = N'Enel Distribución Perú'));
GO

-- 4. Clientes
INSERT INTO Cliente (razon_social, tipo_documento, nro_documento, direccion_fiscal, telefono_contacto, email_contacto) VALUES 
(N'Industrias Metalmecánicas VES S.A.C.', 'RUC', '20543216789', N'Av. El Sol 1240, Villa el Salvador, Lima', '987654321', N'mantenimiento@vesindustrias.pe'),
(N'Salazar Familia Residencial', 'DNI', '45678912', N'Calle Los Pinos 410, La Molina, Lima', '912345678', N'salazar.hogar@gmail.com'),
(N'Katia y Familia', 'DNI', '78912345', N'Asoc. Las Flores Mz. B Lt. 12, San Juan de Lurigancho, Lima', '934567890', N'katia.vivienda@yahoo.com');
GO

-- 5. Roles del Sistema
INSERT INTO Rol (nombre_rol, descripcion) VALUES 
('Administrador', N'Control total de operaciones, costos y supervisión general'),
('Tecnico', N'Acceso a órdenes de mantenimiento y registro de actividades de campo'),
('ClienteFinal', N'Visualización de ahorro, consumo e histórico de paneles solares');
GO

-- 6. Permisos del Sistema
INSERT INTO Permiso (codigo, descripcion) VALUES 
('VER_DASHBOARD', N'Permite visualizar gráficos de generación y ahorro'),
('GESTIONAR_MANTENIMIENTO', N'Permite crear y actualizar órdenes de trabajo'),
('CONFIGURAR_SISTEMA', N'Permite administrar tarifas y factores de emisión');
GO

-- 7. Asignación Rol-Permiso
INSERT INTO Rol_Permiso (id_rol, id_permiso) VALUES 
((SELECT id_rol FROM Rol WHERE nombre_rol = 'Administrador'), (SELECT id_permiso FROM Permiso WHERE codigo = 'VER_DASHBOARD')),
((SELECT id_rol FROM Rol WHERE nombre_rol = 'Administrador'), (SELECT id_permiso FROM Permiso WHERE codigo = 'GESTIONAR_MANTENIMIENTO')),
((SELECT id_rol FROM Rol WHERE nombre_rol = 'Administrador'), (SELECT id_permiso FROM Permiso WHERE codigo = 'CONFIGURAR_SISTEMA')),
((SELECT id_rol FROM Rol WHERE nombre_rol = 'Tecnico'), (SELECT id_permiso FROM Permiso WHERE codigo = 'GESTIONAR_MANTENIMIENTO')),
((SELECT id_rol FROM Rol WHERE nombre_rol = 'ClienteFinal'), (SELECT id_permiso FROM Permiso WHERE codigo = 'VER_DASHBOARD'));
GO

-- 8. Usuarios del Sistema
INSERT INTO Usuario (nombre_completo, email, password_hash, telefono, estado, intentos_fallidos, id_rol, id_cliente) VALUES 
(N'Elias (Adm. Operaciones)', N'elias.admin@vesindustrias.pe', 'HASH_SHA256_ABC1', '987654321', 'Activo', 0, (SELECT id_rol FROM Rol WHERE nombre_rol = 'Administrador'), (SELECT id_cliente FROM Cliente WHERE nro_documento = '20543216789')),
(N'Ing. Salazar', N'salazar.hogar@gmail.com', 'HASH_SHA256_XYZ2', '912345678', 'Activo', 0, (SELECT id_rol FROM Rol WHERE nombre_rol = 'ClienteFinal'), (SELECT id_cliente FROM Cliente WHERE nro_documento = '45678912')),
(N'Katia', N'katia.vivienda@yahoo.com', 'HASH_SHA256_DEF3', '934567890', 'Activo', 0, (SELECT id_rol FROM Rol WHERE nombre_rol = 'ClienteFinal'), (SELECT id_cliente FROM Cliente WHERE nro_documento = '78912345')),
(N'Carlos Pérez (Técnico)', N'carlos.tecnico@solarpulse.pe', 'HASH_SHA256_TECH4', '955443322', 'Activo', 0, (SELECT id_rol FROM Rol WHERE nombre_rol = 'Tecnico'), (SELECT id_cliente FROM Cliente WHERE nro_documento = '20543216789'));
GO

-- 9. Especialidades técnicas
INSERT INTO Especialidad (nombre) VALUES 
(N'Termografía y Paneles Solares'),
(N'Inversores y Cableado DC/AC'),
(N'Mantenimiento Preventivo y Limpieza');
GO

-- 10. Técnicos
INSERT INTO Tecnico (codigo_empleado, disponibilidad, calificacion_promedio, id_usuario) VALUES 
('TEC-001', 'Disponible', 4.85, (SELECT id_usuario FROM Usuario WHERE email = N'carlos.tecnico@solarpulse.pe'));
GO

-- 11. Relación Técnico - Especialidad
INSERT INTO Tecnico_Especialidad (id_tecnico, id_especialidad) VALUES 
((SELECT id_tecnico FROM Tecnico WHERE codigo_empleado = 'TEC-001'), (SELECT id_especialidad FROM Especialidad WHERE nombre = N'Termografía y Paneles Solares')),
((SELECT id_tecnico FROM Tecnico WHERE codigo_empleado = 'TEC-001'), (SELECT id_especialidad FROM Especialidad WHERE nombre = N'Mantenimiento Preventivo y Limpieza'));
GO

-- 12. Instalaciones
INSERT INTO Instalacion (nombre, ubicacion_lat, ubicacion_long, direccion, capacidad_nominal_kw, fecha_puesta_marcha, estado_operativo, id_cliente, id_tarifa, potencia_contratada_kw, id_factor_emision) VALUES 
(N'Planta Industrial VES - Techo Norte', -12.2185000, -76.9372000, N'Av. El Sol 1240, Villa el Salvador, Lima', 75.50, '2023-01-15', 'Operativa', (SELECT id_cliente FROM Cliente WHERE nro_documento = '20543216789'), (SELECT id_tarifa FROM Tarifa_electrica WHERE tipo_tarifa = 'BT5A' AND id_distribuidora = (SELECT id_distribuidora FROM Distribuidora WHERE nombre = N'Luz del Sur S.A.A.')), 60.00, (SELECT id_factor_emision FROM Factor_emision WHERE anio_vigencia = 2026)),
(N'Residencia Salazar - La Molina', -12.0835000, -76.9451000, N'Calle Los Pinos 410, La Molina, Lima', 4.80, '2024-03-10', 'Operativa', (SELECT id_cliente FROM Cliente WHERE nro_documento = '45678912'), (SELECT id_tarifa FROM Tarifa_electrica WHERE tipo_tarifa = 'BT5B' AND id_distribuidora = (SELECT id_distribuidora FROM Distribuidora WHERE nombre = N'Enel Distribución Perú')), 5.00, (SELECT id_factor_emision FROM Factor_emision WHERE anio_vigencia = 2026));
GO

-- 13. Modelos de Panel Solar
INSERT INTO Modelo_panel (marca, modelo, potencia_nominal_w) VALUES 
(N'JA Solar', N'JAM72S30-540/MR', 540.00),
(N'Canadian Solar', N'HiKu6 CS6W-400MS', 400.00);
GO

-- 14. Paneles Solares (PAN-MOL-002 queda sin sensor intencionalmente para validar Consulta 3 LEFT JOIN)
INSERT INTO Panel_Solar (codigo_serie, angulo_inclinacion, orientacion, estado, id_instalacion, id_modelo_panel) VALUES 
('PAN-MOL-001', 15.00, 'Norte', 'Optimo', (SELECT id_instalacion FROM Instalacion WHERE nombre = N'Residencia Salazar - La Molina'), (SELECT id_modelo_panel FROM Modelo_panel WHERE modelo = N'HiKu6 CS6W-400MS')),
('PAN-MOL-002', 15.00, 'Norte', 'Optimo', (SELECT id_instalacion FROM Instalacion WHERE nombre = N'Residencia Salazar - La Molina'), (SELECT id_modelo_panel FROM Modelo_panel WHERE modelo = N'HiKu6 CS6W-400MS')),
('PAN-VES-101', 20.00, 'Norte', 'Degradado', (SELECT id_instalacion FROM Instalacion WHERE nombre = N'Planta Industrial VES - Techo Norte'), (SELECT id_modelo_panel FROM Modelo_panel WHERE modelo = N'JAM72S30-540/MR'));
GO

-- 15. Sensores IoT
INSERT INTO Sensor_iot (identificador_hardware, mac_address, tipo_sensor, frecuencia_muestreo_seg, estado_conexion, id_panel_solar) VALUES 
('IOT-SEN-MOL01', 'AA:BB:CC:11:22:33', 'Monitoreo Voltaje/Temperatura', 900, 'Online', (SELECT id_panel_solar FROM Panel_Solar WHERE codigo_serie = 'PAN-MOL-001')),
('IOT-SEN-VES101', 'AA:BB:CC:44:55:66', 'Termografia e Irradiancia', 900, 'Online', (SELECT id_panel_solar FROM Panel_Solar WHERE codigo_serie = 'PAN-VES-101'));
GO

-- 16. Mediciones (Incluye registros en enero 2026 para validar Consulta 18 y noviembre 2026)
INSERT INTO Medicion (timestamp_registro, voltaje_v, corriente_a, temperatura_celda_c, irradiancia_w_m2, id_sensor_iot) VALUES 
('2026-01-15 12:00:00.000', 37.800, 9.100, 46.20, 880.00, (SELECT id_sensor_iot FROM Sensor_iot WHERE identificador_hardware = 'IOT-SEN-MOL01')),
('2026-01-15 12:15:00.000', 38.000, 9.250, 47.00, 890.00, (SELECT id_sensor_iot FROM Sensor_iot WHERE identificador_hardware = 'IOT-SEN-MOL01')),
('2026-11-01 10:00:00.000', 36.500, 8.900, 48.50, 850.00, (SELECT id_sensor_iot FROM Sensor_iot WHERE identificador_hardware = 'IOT-SEN-MOL01')),
('2026-11-01 10:15:00.000', 36.800, 9.100, 50.10, 870.00, (SELECT id_sensor_iot FROM Sensor_iot WHERE identificador_hardware = 'IOT-SEN-MOL01')),
('2026-11-01 10:00:00.000', 42.100, 9.800, 68.20, 950.00, (SELECT id_sensor_iot FROM Sensor_iot WHERE identificador_hardware = 'IOT-SEN-VES101')),
('2026-11-01 10:15:00.000', 41.500, 9.400, 72.50, 960.00, (SELECT id_sensor_iot FROM Sensor_iot WHERE identificador_hardware = 'IOT-SEN-VES101'));
GO

-- 17. Consumo de energía
INSERT INTO Consumo_energia (fecha_hora, intervalo_min, energia_consumida_kwh, id_instalacion) VALUES 
('2026-11-01 10:00:00', 15, 18.2500, (SELECT id_instalacion FROM Instalacion WHERE nombre = N'Planta Industrial VES - Techo Norte')),
('2026-11-01 10:15:00', 15, 17.8000, (SELECT id_instalacion FROM Instalacion WHERE nombre = N'Planta Industrial VES - Techo Norte')),
('2026-11-01 10:00:00', 15, 1.2000, (SELECT id_instalacion FROM Instalacion WHERE nombre = N'Residencia Salazar - La Molina'));
GO

-- 18. Anomalías (4 anomalías en VES para que la Consulta 5 HAVING COUNT(*) > 3 devuelva resultados)
INSERT INTO Anomalia (fecha_deteccion, tipo_anomalia, valor_esperado, valor_leido, severidad, id_sensor_iot) VALUES 
('2026-09-10 11:00:00', 'Sombreado', 500.000, 310.000, 'Media', (SELECT id_sensor_iot FROM Sensor_iot WHERE identificador_hardware = 'IOT-SEN-VES101')),
('2026-10-05 13:30:00', 'Degradacion', 510.000, 420.000, 'Media', (SELECT id_sensor_iot FROM Sensor_iot WHERE identificador_hardware = 'IOT-SEN-VES101')),
('2026-10-20 14:15:00', 'Circuito abierto', 45.000, 0.000, 'Critica', (SELECT id_sensor_iot FROM Sensor_iot WHERE identificador_hardware = 'IOT-SEN-VES101')),
('2026-11-01 10:00:00', 'Hotspot', 45.000, 68.200, 'Alta', (SELECT id_sensor_iot FROM Sensor_iot WHERE identificador_hardware = 'IOT-SEN-VES101'));
GO

-- 19. Alertas
INSERT INTO Alerta (fecha_generacion, mensaje, recomendacion, canal_envio, estado, id_anomalia) VALUES 
('2026-09-10 11:01:00', N'Caída de generación por obstrucción parcial en panel.', N'Limpiar polvo industrial acumulado en la superficie.', 'Correo', 'Atendida', (SELECT id_anomalia FROM Anomalia WHERE tipo_anomalia = 'Sombreado' AND fecha_deteccion = '2026-09-10 11:00:00')),
('2026-10-05 13:31:00', N'Rendimiento inferior al esperado en módulo norte.', N'Programar inspección de celdas y diodos bypass.', 'Push', 'Atendida', (SELECT id_anomalia FROM Anomalia WHERE tipo_anomalia = 'Degradacion' AND fecha_deteccion = '2026-10-05 13:30:00')),
('2026-10-20 14:16:00', N'Pérdida de voltaje en string principal del techo norte.', N'Revisar conectores MC4 y fusibles de línea DC.', 'SMS', 'Atendida', (SELECT id_anomalia FROM Anomalia WHERE tipo_anomalia = 'Circuito abierto' AND fecha_deteccion = '2026-10-20 14:15:00')),
('2026-11-01 10:01:00', N'Se ha detectado un punto de calor elevado en el panel de la planta norte. Requiere revisión.', N'Verificar la limpieza y libre sombra de la celda afectada.', 'WhatsApp', 'No leida', (SELECT id_anomalia FROM Anomalia WHERE tipo_anomalia = 'Hotspot' AND fecha_deteccion = '2026-11-01 10:00:00'));
GO

-- 20. Incidencias (La incidencia 1 queda Abierta para validar el Procedimiento 14; en total son 4 para la Consulta 5)
INSERT INTO Incidencia (titulo, descripcion_detallada, prioridad, estado, fecha_apertura, fecha_cierre, tiempo_inactivo_min, perdida_estimada_pen, id_alerta) VALUES 
(N'Sobrecalentamiento (Hotspot) en Panel Techo Norte', N'El sensor IoT detectó una temperatura anómala de celda superior a 68°C con caída de rendimiento.', 'Alta', 'Abierta', '2026-11-01 10:05:00', NULL, 45, 320.50, (SELECT id_alerta FROM Alerta WHERE canal_envio = 'WhatsApp' AND fecha_generacion = '2026-11-01 10:01:00')),
(N'Obstrucción por hollín en Planta VES', N'Sombreado parcial detectado en monitoreo matutino.', 'Baja', 'Cerrada', '2026-09-10 11:10:00', '2026-09-11 16:00:00', 120, 85.00, (SELECT id_alerta FROM Alerta WHERE canal_envio = 'Correo' AND fecha_generacion = '2026-09-10 11:01:00')),
(N'Desgaste prematuro de encapsulante', N'Degradación óptica en celdas del bloque industrial.', 'Media', 'Cerrada', '2026-10-05 14:00:00', '2026-10-07 18:00:00', 180, 210.00, (SELECT id_alerta FROM Alerta WHERE canal_envio = 'Push' AND fecha_generacion = '2026-10-05 13:31:00')),
(N'Desconexión de línea DC en string 1', N'Falso contacto en terminal de salida del panel PAN-VES-101.', 'Urgente', 'Cerrada', '2026-10-20 14:20:00', '2026-10-20 17:30:00', 190, 450.00, (SELECT id_alerta FROM Alerta WHERE canal_envio = 'SMS' AND fecha_generacion = '2026-10-20 14:16:00'));
GO

-- 21. Órdenes de Mantenimiento
INSERT INTO Orden_mantenimiento (tipo_mantenimiento, fecha_programada, fecha_ejecucion, estado, id_incidencia, id_tecnico) VALUES 
('Correctivo', '2026-11-02', '2026-11-02', 'En progreso', (SELECT id_incidencia FROM Incidencia WHERE titulo = N'Sobrecalentamiento (Hotspot) en Panel Techo Norte'), (SELECT id_tecnico FROM Tecnico WHERE codigo_empleado = 'TEC-001'));
GO

-- 22. Catálogo de Repuestos
INSERT INTO Repuesto (codigo_sku, nombre, stock_actual, costo_unitario_estandar) VALUES 
('REP-CON-MC4', N'Conector Solar MC4 Waterproof', 50, 15.50),
('REP-CAB-10AWG', N'Cable Solar fotovoltaico 10 AWG', 120, 4.20);
GO

-- 23. Detalle de Presupuesto (Se inserta REP-CAB-10AWG para dejar libre REP-CON-MC4 id_repuesto=1 para la Consulta 17)
INSERT INTO Detalle_presupuesto (cantidad, precio_unitario, id_orden_manten, id_repuesto) VALUES 
(5.00, 4.20, (SELECT TOP 1 id_orden_manten FROM Orden_mantenimiento ORDER BY id_orden_manten ASC), (SELECT id_repuesto FROM Repuesto WHERE codigo_sku = 'REP-CAB-10AWG'));
GO

-- 24. Actividades de mantenimiento realizadas
INSERT INTO Actividad_mantenimiento (descripcion_tarea, tiempo_estimado_min, tiempo_real_min, resultado, observaciones, id_orden_manten, id_tecnico) VALUES 
(N'Revisión térmica e inspección de cableado en celda afectada', 60, 50, 'Exitosa', N'Se verificó el estado de la línea y se preparó el cambio de conectores.', (SELECT TOP 1 id_orden_manten FROM Orden_mantenimiento ORDER BY id_orden_manten ASC), (SELECT id_tecnico FROM Tecnico WHERE codigo_empleado = 'TEC-001'));
GO

-- 25. Costos de mantenimiento liquidados
INSERT INTO Costo_mantenimiento (costo_mano_obra, costo_materiales_repuestos, costo_adicional_viaticos, moneda, fecha_registro_costo, id_orden_manten) VALUES 
(120.00, 21.00, 20.00, 'PEN', '2026-11-02 14:00:00', (SELECT TOP 1 id_orden_manten FROM Orden_mantenimiento ORDER BY id_orden_manten ASC));
GO
```

### 4.3.2. Scripts de creación y carga de datos de la base de datos no relacional

***Scripts de exportación de datos a la base de datos SQL a  MongoDB***

```SQL Server

USE SolarPulseIoT;
GO

/* 01. clientes.csv -> stg_Cliente */
SELECT id_cliente, razon_social, tipo_documento, nro_documento,
       direccion_fiscal, telefono_contacto, email_contacto
FROM dbo.Cliente
ORDER BY id_cliente;
GO

/* 02. roles.csv -> stg_Rol */
SELECT id_rol, nombre_rol, descripcion
FROM dbo.Rol
ORDER BY id_rol;
GO

/* 03. permisos.csv -> stg_Permiso */
SELECT id_permiso, codigo, descripcion
FROM dbo.Permiso
ORDER BY id_permiso;
GO

/* 04. rol_permiso.csv -> stg_Rol_Permiso */
SELECT id_rol, id_permiso
FROM dbo.Rol_Permiso
ORDER BY id_rol, id_permiso;
GO

/* 05. usuarios.csv -> stg_Usuario */
SELECT id_usuario, nombre_completo, email, password_hash, telefono,
       estado, intentos_fallidos, id_rol, id_cliente
FROM dbo.Usuario
ORDER BY id_usuario;
GO

/* 06. tecnicos.csv -> stg_Tecnico */
SELECT id_tecnico, codigo_empleado, disponibilidad,
       calificacion_promedio, id_usuario
FROM dbo.Tecnico
ORDER BY id_tecnico;
GO

/* 07. especialidades.csv -> stg_Especialidad */
SELECT id_especialidad, nombre
FROM dbo.Especialidad
ORDER BY id_especialidad;
GO

/* 08. tecnico_especialidad.csv -> stg_Tecnico_Especialidad */
SELECT id_tecnico, id_especialidad
FROM dbo.Tecnico_Especialidad
ORDER BY id_tecnico, id_especialidad;
GO

/* 09. distribuidoras.csv -> stg_Distribuidora */
SELECT id_distribuidora, nombre
FROM dbo.Distribuidora
ORDER BY id_distribuidora;
GO

/* 10. tarifas.csv -> stg_Tarifa_electrica */
SELECT id_tarifa, tipo_tarifa, costo_kwh, CONVERT(nvarchar(3), moneda) AS moneda, id_distribuidora
FROM dbo.Tarifa_electrica
ORDER BY id_tarifa;
GO

/* 11. factores_emision.csv -> stg_Factor_emision */
SELECT id_factor_emision, nombre_red, kg_co2_kwh, anio_vigencia
FROM dbo.Factor_emision
ORDER BY id_factor_emision;
GO

/* 12. instalaciones.csv -> stg_Instalacion */
SELECT id_instalacion, nombre, ubicacion_lat, ubicacion_long, direccion,
       capacidad_nominal_kw,
       CONVERT(nvarchar(10), fecha_puesta_marcha, 23) AS fecha_puesta_marcha,
       estado_operativo, id_cliente, id_tarifa, potencia_contratada_kw,
       id_factor_emision
FROM dbo.Instalacion
ORDER BY id_instalacion;
GO

/* 13. modelos_panel.csv -> stg_Modelo_panel */
SELECT id_modelo_panel, marca, modelo, potencia_nominal_w
FROM dbo.Modelo_panel
ORDER BY id_modelo_panel;
GO

/* 14. paneles_solares.csv -> stg_Panel_Solar */
SELECT id_panel_solar, codigo_serie, angulo_inclinacion, orientacion,
       estado, id_instalacion, id_modelo_panel
FROM dbo.Panel_Solar
ORDER BY id_panel_solar;
GO

/* 15. sensores_iot.csv -> stg_Sensor_iot */
SELECT id_sensor_iot, identificador_hardware, mac_address, tipo_sensor,
       frecuencia_muestreo_seg, estado_conexion, id_panel_solar
FROM dbo.Sensor_iot
ORDER BY id_sensor_iot;
GO

/* 16. mediciones.csv -> stg_Medicion */
SELECT id_medicion,
       CONVERT(nvarchar(23), timestamp_registro, 126) AS timestamp_registro,
       voltaje_v, corriente_a, temperatura_celda_c, irradiancia_w_m2,
       id_sensor_iot
FROM dbo.Medicion
ORDER BY id_medicion;
GO

/* 17. consumos_energia.csv -> stg_Consumo_energia */
SELECT id_consumo,
       CONVERT(nvarchar(19), fecha_hora, 126) AS fecha_hora,
       intervalo_min, energia_consumida_kwh, id_instalacion
FROM dbo.Consumo_energia
ORDER BY id_consumo;
GO

/* 18. anomalias.csv -> stg_Anomalia */
SELECT id_anomalia,
       CONVERT(nvarchar(19), fecha_deteccion, 126) AS fecha_deteccion,
       tipo_anomalia, valor_esperado, valor_leido, severidad, id_sensor_iot
FROM dbo.Anomalia
ORDER BY id_anomalia;
GO

/* 19. alertas.csv -> stg_Alerta */
SELECT id_alerta,
       CONVERT(nvarchar(19), fecha_generacion, 126) AS fecha_generacion,
       mensaje, recomendacion, canal_envio, estado, id_anomalia
FROM dbo.Alerta
ORDER BY id_alerta;
GO

/* 20. incidencias.csv -> stg_Incidencia */
SELECT id_incidencia, titulo, descripcion_detallada, prioridad, estado,
       CONVERT(nvarchar(19), fecha_apertura, 126) AS fecha_apertura,
       CASE WHEN fecha_cierre IS NULL THEN NULL
            ELSE CONVERT(nvarchar(19), fecha_cierre, 126) END AS fecha_cierre,
       tiempo_inactivo_min, perdida_estimada_pen, id_alerta
FROM dbo.Incidencia
ORDER BY id_incidencia;
GO

/* 21. ordenes_mantenimiento.csv -> stg_Orden_mantenimiento */
SELECT id_orden_manten, tipo_mantenimiento,
       CONVERT(nvarchar(10), fecha_programada, 23) AS fecha_programada,
       CASE WHEN fecha_ejecucion IS NULL THEN NULL
            ELSE CONVERT(nvarchar(10), fecha_ejecucion, 23) END AS fecha_ejecucion,
       estado, id_incidencia, id_tecnico
FROM dbo.Orden_mantenimiento
ORDER BY id_orden_manten;
GO

/* 22. actividades_mantenimiento.csv -> stg_Actividad_mantenimiento */
SELECT id_actividad_manten, descripcion_tarea, tiempo_estimado_min,
       tiempo_real_min, resultado, observaciones, id_orden_manten, id_tecnico
FROM dbo.Actividad_mantenimiento
ORDER BY id_actividad_manten;
GO

/* 23. costos_mantenimiento.csv -> stg_Costo_mantenimiento */
SELECT id_costo_manten, costo_mano_obra, costo_materiales_repuestos,
       costo_adicional_viaticos, CONVERT(nvarchar(3), moneda) AS moneda,
       CONVERT(nvarchar(19), fecha_registro_costo, 126) AS fecha_registro_costo,
       id_orden_manten
FROM dbo.Costo_mantenimiento
ORDER BY id_costo_manten;
GO

/* 24. repuestos.csv -> stg_Repuesto */
SELECT id_repuesto, codigo_sku, nombre, stock_actual, costo_unitario_estandar
FROM dbo.Repuesto
ORDER BY id_repuesto;
GO

/* 25. detalles_presupuesto.csv -> stg_Detalle_presupuesto */
SELECT id_detalle_presupuesto, cantidad, precio_unitario,
       id_orden_manten, id_repuesto
FROM dbo.Detalle_presupuesto
ORDER BY id_detalle_presupuesto;
GO
```

***Importamos todos los archivos CSV obtenidos del anterior script para armar nuestras collection en MongoDB***

> **Artefacto:** Archivos exportados a CSV de SQL Server

<p align="center">
  <img src="assets/Chapter-4/archivos_exportados.png" alt="Archivos CSV exportados de SQL Server de SolarPulseIoT" width="800px">
</p>


> **Artefacto:** Archivos Importados de CSV a MongoDB Compass

<p align="center">
  <img src="assets/Chapter-4/archivos_importados.png" alt="Archivos CSV importa a MongoDB Compass de SolarPulseIoT" width="800px">
</p>

***Después de tener todas nuestras 25 colecciones importadas de SQL creamos un Script para crear nuestras 14 colecciones agrupadas que vamos a usar en MongoDB***

```Javascript
const SRC = {
  Rol: 'stg_Rol',
  Rol_Permiso: 'stg_Rol_Permiso',
  Permiso: 'stg_Permiso',
  Usuario: 'stg_Usuario',
  Cliente: 'stg_Cliente',
  Tecnico: 'stg_Tecnico',
  Especialidad: 'stg_Especialidad',
  Tecnico_Especialidad: 'stg_Tecnico_Especialidad',
  Distribuidora: 'stg_Distribuidora',
  Tarifa: 'stg_Tarifa_electrica',
  Factor: 'stg_Factor_emision',
  Instalacion: 'stg_Instalacion',
  Modelo: 'stg_Modelo_panel',
  Panel: 'stg_Panel_Solar',
  Sensor: 'stg_Sensor_iot',
  Medicion: 'stg_Medicion',
  Consumo: 'stg_Consumo_energia',
  Anomalia: 'stg_Anomalia',
  Alerta: 'stg_Alerta',
  Incidencia: 'stg_Incidencia',
  Orden: 'stg_Orden_mantenimiento',
  Actividad: 'stg_Actividad_mantenimiento',
  Costo: 'stg_Costo_mantenimiento',
  Repuesto: 'stg_Repuesto',
  Detalle: 'stg_Detalle_presupuesto'
};

function source(name) {
  return db.getCollection(SRC[name]);
}

function run(name, pipeline) {
  source(name).aggregate(pipeline, { allowDiskUse: true }).toArray();
}

function asDate(field) {
  return {
    $let: {
      vars: {
        fechaTexto: {
          $convert: {
            input: field,
            to: 'string',
            onError: '',
            onNull: ''
          }
        }
      },
      in: {
        $cond: [
          {
            $regexMatch: {
              input: '$$fechaTexto',
              regex: /^\d{2}\/\d{2}\/\d{4}$/
            }
          },
          {
            $dateFromString: {
              dateString: '$$fechaTexto',
              format: '%d/%m/%Y',
              onError: null,
              onNull: null
            }
          },
          {
            $convert: {
              input: field,
              to: 'date',
              onError: null,
              onNull: null
            }
          }
        ]
      }
    }
  };
}

function asNumber(field) {
  return {
    $convert: {
      input: field,
      to: 'double',
      onError: null,
      onNull: null
    }
  };
}

function writeTo(collection) {
  return {
    $merge: {
      into: collection,
      on: '_id',
      whenMatched: 'replace',
      whenNotMatched: 'insert'
    }
  };
}

// ================================================================
// 1. ROLES
// Embedding Pattern: permisos dentro de cada rol.
// ================================================================

print('1/14 - Construyendo roles');

run('Rol', [
  {
    $lookup: {
      from: SRC.Rol_Permiso,
      localField: 'id_rol',
      foreignField: 'id_rol',
      as: 'rp'
    }
  },
  {
    $lookup: {
      from: SRC.Permiso,
      localField: 'rp.id_permiso',
      foreignField: 'id_permiso',
      as: 'permisos_src'
    }
  },
  {
    $project: {
      _id: '$id_rol',
      nombre_rol: 1,
      descripcion: 1,
      permisos: {
        $map: {
          input: '$permisos_src',
          as: 'p',
          in: {
            codigo: '$$p.codigo',
            descripcion: '$$p.descripcion'
          }
        }
      }
    }
  },
  writeTo('roles')
]);

// ================================================================
// 2. CLIENTES
// ================================================================

print('2/14 - Construyendo clientes');

run('Cliente', [
  {
    $project: {
      _id: '$id_cliente',
      razon_social: 1,
      tipo_documento: 1,
      nro_documento: 1,
      direccion_fiscal: 1,
      telefono_contacto: 1,
      email_contacto: 1
    }
  },
  writeTo('clientes')
]);

// ================================================================
// 3. USUARIOS
// Extended Reference Pattern: rol.
// Embedding Pattern: perfil tecnico y especialidades.
// Referencing Pattern: cliente_id.
// ================================================================

print('3/14 - Construyendo usuarios y perfil tecnico');

run('Usuario', [
  {
    $lookup: {
      from: SRC.Rol,
      localField: 'id_rol',
      foreignField: 'id_rol',
      as: 'rol'
    }
  },
  {
    unwind:'rol'
  },
  {
    $lookup: {
      from: SRC.Cliente,
      localField: 'id_cliente',
      foreignField: 'id_cliente',
      as: 'cliente'
    }
  },
  {
    $unwind: {
      path: '$cliente',
      preserveNullAndEmptyArrays: true
    }
  },
  {
    $lookup: {
      from: SRC.Tecnico,
      localField: 'id_usuario',
      foreignField: 'id_usuario',
      as: 'tecnico'
    }
  },
  {
    $unwind: {
      path: '$tecnico',
      preserveNullAndEmptyArrays: true
    }
  },
  {
    $lookup: {
      from: SRC.Tecnico_Especialidad,
      localField: 'tecnico.id_tecnico',
      foreignField: 'id_tecnico',
      as: 'te'
    }
  },
  {
    $lookup: {
      from: SRC.Especialidad,
      localField: 'te.id_especialidad',
      foreignField: 'id_especialidad',
      as: 'esp'
    }
  },
  {
    $project: {
      _id: '$id_usuario',
      nombre_completo: 1,
      email: 1,
      password_hash: 1,
      telefono: 1,
      estado: 1,
      intentos_fallidos: 1,

      rol: {
        rol_id: '$rol.id_rol',
        nombre_rol: '$rol.nombre_rol'
      },

      cliente_id: '$id_cliente',

      perfil_tecnico: {
        $cond: [
          {
            $ne: [
              { ifNull:['tecnico.id_tecnico', null] },
              null
            ]
          },
          {
            tecnico_id: '$tecnico.id_tecnico',
            codigo_empleado: '$tecnico.codigo_empleado',
            disponibilidad: '$tecnico.disponibilidad',
            calificacion_promedio: '$tecnico.calificacion_promedio',

            especialidades: {
              $map: {
                input: '$esp',
                as: 'e',
                in: {
                  especialidad_id: '$$e.id_especialidad',
                  nombre: '$$e.nombre'
                }
              }
            }
          },
          '$$REMOVE'
        ]
      }
    }
  },
  writeTo('usuarios')
]);

// ================================================================
// 4. TARIFAS
// Embedding Pattern: distribuidora dentro de tarifa.
// ================================================================

print('4/14 - Construyendo tarifas');

run('Tarifa', [
  {
    $lookup: {
      from: SRC.Distribuidora,
      localField: 'id_distribuidora',
      foreignField: 'id_distribuidora',
      as: 'dist'
    }
  },
  {
    unwind:'dist'
  },
  {
    $project: {
      _id: '$id_tarifa',
      tipo_tarifa: 1,
      costo_kwh: 1,
      moneda: 1,

      distribuidora: {
        distribuidora_id: '$id_distribuidora',
        nombre: '$dist.nombre'
      }
    }
  },
  writeTo('tarifas')
]);

// ================================================================
// 5. FACTORES DE EMISION
// ================================================================

print('5/14 - Construyendo factores_emision');

run('Factor', [
  {
    $project: {
      _id: '$id_factor_emision',
      nombre_red: 1,
      kg_co2_kwh: 1,
      anio_vigencia: 1
    }
  },
  writeTo('factores_emision')
]);

// ================================================================
// 6. MODELOS DE PANELES
// ================================================================

print('6/14 - Construyendo modelos_panel');

run('Modelo', [
  {
    $project: {
      _id: '$id_modelo_panel',
      marca: 1,
      modelo: 1,
      potencia_nominal_w: 1
    }
  },
  writeTo('modelos_panel')
]);

// ================================================================
// 7. REPUESTOS
// ================================================================

print('7/14 - Construyendo repuestos');

run('Repuesto', [
  {
    $project: {
      _id: '$id_repuesto',
      codigo_sku: 1,
      nombre: 1,
      stock_actual: 1,
      costo_unitario_estandar: 1
    }
  },
  writeTo('repuestos')
]);

// ================================================================
// 8. ANOMALIAS
// Referencing Pattern: sensor, panel e instalacion.
// ================================================================

print('8/14 - Construyendo anomalias con contexto de instalacion');

run('Anomalia', [
  {
    $lookup: {
      from: SRC.Sensor,
      localField: 'id_sensor_iot',
      foreignField: 'id_sensor_iot',
      as: 'sensor'
    }
  },
  {
    unwind:'sensor'
  },
  {
    $lookup: {
      from: SRC.Panel,
      localField: 'sensor.id_panel_solar',
      foreignField: 'id_panel_solar',
      as: 'panel'
    }
  },
  {
    unwind:'panel'
  },
  {
    $project: {
      _id: '$id_anomalia',
      fecha_deteccion: asDate('$fecha_deteccion'),
      tipo_anomalia: 1,
      valor_esperado: 1,
      valor_leido: 1,
      severidad: 1,
      sensor_id: '$sensor.id_sensor_iot',
      panel_id: '$panel.id_panel_solar',
      instalacion_id: '$panel.id_instalacion'
    }
  },
  writeTo('anomalias')
]);

// ================================================================
// 9. ALERTAS
// Extended Reference Pattern: datos de anomalia e instalacion.
// ================================================================

print('9/14 - Construyendo alertas');

run('Alerta', [
  {
    $lookup: {
      from: 'anomalias',
      localField: 'id_anomalia',
      foreignField: '_id',
      as: 'anomalia'
    }
  },
  {
    unwind:'anomalia'
  },
  {
    $project: {
      _id: '$id_alerta',
      fecha_generacion: asDate('$fecha_generacion'),
      mensaje: 1,
      recomendacion: 1,
      canal_envio: 1,
      estado: 1,

      anomalia: {
        anomalia_id: '$anomalia._id',
        tipo_anomalia: '$anomalia.tipo_anomalia',
        severidad: '$anomalia.severidad',
        valor_leido: '$anomalia.valor_leido'
      },

      instalacion_id: '$anomalia.instalacion_id'
    }
  },
  writeTo('alertas')
]);

// ================================================================
// 10. INCIDENCIAS
// Extended Reference Pattern: alerta, anomalia e instalacion.
// ================================================================

print('10/14 - Construyendo incidencias');

run('Incidencia', [
  {
    $lookup: {
      from: 'alertas',
      localField: 'id_alerta',
      foreignField: '_id',
      as: 'alerta'
    }
  },
  {
    unwind:'alerta'
  },
  {
    $project: {
      _id: '$id_incidencia',
      titulo: 1,
      descripcion_detallada: 1,
      prioridad: 1,
      estado: 1,
      fecha_apertura: asDate('$fecha_apertura'),
      fecha_cierre: asDate('$fecha_cierre'),
      tiempo_inactivo_min: 1,
      perdida_estimada_pen: 1,

      alerta: {
        alerta_id: '$alerta._id',
        mensaje: '$alerta.mensaje',
        fecha_generacion: '$alerta.fecha_generacion'
      },

      anomalia_id: '$alerta.anomalia.anomalia_id',
      instalacion_id: '$alerta.instalacion_id'
    }
  },
  writeTo('incidencias')
]);

// ================================================================
// 11. ORDENES DE MANTENIMIENTO
// Embedding Pattern: actividades, presupuesto y costo.
// Extended Reference Pattern: instalacion y tecnico.
// ================================================================

print('11/14 - Construyendo ordenes_mantenimiento');

run('Orden', [
  {
    $lookup: {
      from: 'incidencias',
      localField: 'id_incidencia',
      foreignField: '_id',
      as: 'inc'
    }
  },
  {
    unwind:'inc'
  },
  {
    $lookup: {
      from: SRC.Tecnico,
      localField: 'id_tecnico',
      foreignField: 'id_tecnico',
      as: 'tec'
    }
  },
  {
    unwind:'tec'
  },
  {
    $lookup: {
      from: SRC.Usuario,
      localField: 'tec.id_usuario',
      foreignField: 'id_usuario',
      as: 'usr'
    }
  },
  {
    unwind:'usr'
  },
  {
    $lookup: {
      from: SRC.Actividad,
      localField: 'id_orden_manten',
      foreignField: 'id_orden_manten',
      as: 'actividades'
    }
  },
  {
    $lookup: {
      from: SRC.Detalle,
      localField: 'id_orden_manten',
      foreignField: 'id_orden_manten',
      as: 'detalles'
    }
  },
  {
    $lookup: {
      from: SRC.Repuesto,
      localField: 'detalles.id_repuesto',
      foreignField: 'id_repuesto',
      as: 'repuestos_src'
    }
  },
  {
    $lookup: {
      from: SRC.Costo,
      localField: 'id_orden_manten',
      foreignField: 'id_orden_manten',
      as: 'costos'
    }
  },
  {
    $project: {
      _id: '$id_orden_manten',
      tipo_mantenimiento: 1,
      fecha_programada: asDate('$fecha_programada'),
      fecha_ejecucion: asDate('$fecha_ejecucion'),
      estado: 1,

      incidencia_id: '$id_incidencia',
      instalacion_id: '$inc.instalacion_id',

      tecnico: {
        tecnico_id: '$tec.id_tecnico',
        codigo_empleado: '$tec.codigo_empleado',
        usuario_id: '$usr.id_usuario',
        nombre_completo: '$usr.nombre_completo'
      },

      actividades: {
        $map: {
          input: '$actividades',
          as: 'a',
          in: {
            actividad_id: '$$a.id_actividad_manten',
            descripcion_tarea: '$$a.descripcion_tarea',
            tiempo_estimado_min: '$$a.tiempo_estimado_min',
            tiempo_real_min: '$$a.tiempo_real_min',
            resultado: '$$a.resultado',
            observaciones: '$$a.observaciones',
            tecnico_id: '$$a.id_tecnico'
          }
        }
      },

      presupuesto: {
        $map: {
          input: '$detalles',
          as: 'd',
          in: {
            detalle_id: '$$d.id_detalle_presupuesto',
            cantidad: '$$d.cantidad',
            precio_unitario: '$$d.precio_unitario',

            repuesto: {
              $let: {
                vars: {
                  r: {
                    $arrayElemAt: [
                      {
                        $filter: {
                          input: '$repuestos_src',
                          as: 'r',
                          cond: {
                            $eq: [
                              '$$r.id_repuesto',
                              '$$d.id_repuesto'
                            ]
                          }
                        }
                      },
                      0
                    ]
                  }
                },
                in: {
                  repuesto_id: '$$d.id_repuesto',
                  codigo_sku: '$$r.codigo_sku',
                  nombre: '$$r.nombre'
                }
              }
            }
          }
        }
      },

      costo: {
        $cond: [
          {
            $gt: [
              { size:'costos' },
              0
            ]
          },
          {
            costo_id: {
              $arrayElemAt: [
                '$costos.id_costo_manten',
                0
              ]
            },
            mano_obra: {
              $arrayElemAt: [
                '$costos.costo_mano_obra',
                0
              ]
            },
            materiales_repuestos: {
              $arrayElemAt: [
                '$costos.costo_materiales_repuestos',
                0
              ]
            },
            adicional_viaticos: {
              $arrayElemAt: [
                '$costos.costo_adicional_viaticos',
                0
              ]
            },
            moneda: {
              $arrayElemAt: [
                '$costos.moneda',
                0
              ]
            },
            fecha_registro: asDate({
              $arrayElemAt: [
                '$costos.fecha_registro_costo',
                0
              ]
            })
          },
          '$$REMOVE'
        ]
      }
    }
  },
  writeTo('ordenes_mantenimiento')
]);

// ================================================================
// 12. INSTALACIONES
// Embedding Pattern: paneles y sensores.
// Subset Pattern: ultimas 5 alertas.
// Extended Reference Pattern: cliente, tarifa y factor de emision.
// GeoJSON: ubicacion.
// ================================================================

print('12/14 - Construyendo instalaciones con paneles, sensores y referencias extendidas');

run('Instalacion', [
  {
    $lookup: {
      from: SRC.Cliente,
      localField: 'id_cliente',
      foreignField: 'id_cliente',
      as: 'cli'
    }
  },
  {
    unwind:'cli'
  },
  {
    $lookup: {
      from: SRC.Tarifa,
      localField: 'id_tarifa',
      foreignField: 'id_tarifa',
      as: 'tar'
    }
  },
  {
    $unwind: {
      path: '$tar',
      preserveNullAndEmptyArrays: true
    }
  },
  {
    $lookup: {
      from: SRC.Distribuidora,
      localField: 'tar.id_distribuidora',
      foreignField: 'id_distribuidora',
      as: 'dis'
    }
  },
  {
    $lookup: {
      from: SRC.Factor,
      localField: 'id_factor_emision',
      foreignField: 'id_factor_emision',
      as: 'fac'
    }
  },
  {
    $lookup: {
      from: SRC.Panel,
      localField: 'id_instalacion',
      foreignField: 'id_instalacion',
      as: 'panels'
    }
  },
  {
    $lookup: {
      from: SRC.Modelo,
      localField: 'panels.id_modelo_panel',
      foreignField: 'id_modelo_panel',
      as: 'models'
    }
  },
  {
    $lookup: {
      from: SRC.Sensor,
      localField: 'panels.id_panel_solar',
      foreignField: 'id_panel_solar',
      as: 'sensors'
    }
  },
  {
    $lookup: {
      from: 'alertas',
      localField: 'id_instalacion',
      foreignField: 'instalacion_id',
      as: 'alerts'
    }
  },
  {
    $project: {
      _id: '$id_instalacion',
      nombre: 1,

      ubicacion: {
        type: 'Point',
        coordinates: [
          { toDouble:'ubicacion_long' },
          { toDouble:'ubicacion_lat' }
        ]
      },

      direccion: 1,
      capacidad_nominal_kw: 1,
      fecha_puesta_marcha: asDate('$fecha_puesta_marcha'),
      estado_operativo: 1,

      cliente: {
        cliente_id: '$cli.id_cliente',
        razon_social: '$cli.razon_social',
        nro_documento: '$cli.nro_documento'
      },

      tarifa: {
        $cond: [
          {
            $ne: [
              { ifNull:['tar.id_tarifa', null] },
              null
            ]
          },
          {
            tarifa_id: '$tar.id_tarifa',
            tipo_tarifa: '$tar.tipo_tarifa',
            costo_kwh: '$tar.costo_kwh',
            moneda: '$tar.moneda',

            distribuidora: {
              $let: {
                vars: {
                  d: {
                    $arrayElemAt: [
                      '$dis',
                      0
                    ]
                  }
                },
                in: {
                  nombre: '$$d.nombre'
                }
              }
            }
          },
          '$$REMOVE'
        ]
      },

      potencia_contratada_kw: 1,

      factor_emision: {
        $cond: [
          {
            $gt: [
              { size:'fac' },
              0
            ]
          },
          {
            factor_emision_id: {
              $arrayElemAt: [
                '$fac.id_factor_emision',
                0
              ]
            },
            nombre_red: {
              $arrayElemAt: [
                '$fac.nombre_red',
                0
              ]
            },
            kg_co2_kwh: {
              $arrayElemAt: [
                '$fac.kg_co2_kwh',
                0
              ]
            },
            anio_vigencia: {
              $arrayElemAt: [
                '$fac.anio_vigencia',
                0
              ]
            }
          },
          '$$REMOVE'
        ]
      },

      paneles: {
        $map: {
          input: '$panels',
          as: 'p',
          in: {
            panel_id: '$$p.id_panel_solar',
            codigo_serie: '$$p.codigo_serie',
            angulo_inclinacion: '$$p.angulo_inclinacion',
            orientacion: '$$p.orientacion',
            estado: '$$p.estado',

            modelo: {
              $let: {
                vars: {
                  m: {
                    $arrayElemAt: [
                      {
                        $filter: {
                          input: '$models',
                          as: 'm',
                          cond: {
                            $eq: [
                              '$$m.id_modelo_panel',
                              '$$p.id_modelo_panel'
                            ]
                          }
                        }
                      },
                      0
                    ]
                  }
                },
                in: {
                  modelo_id: '$$p.id_modelo_panel',
                  marca: '$$m.marca',
                  modelo: '$$m.modelo',
                  potencia_nominal_w: '$$m.potencia_nominal_w'
                }
              }
            },

            sensores: {
              $map: {
                input: {
                  $filter: {
                    input: '$sensors',
                    as: 's',
                    cond: {
                      $eq: [
                        '$$s.id_panel_solar',
                        '$$p.id_panel_solar'
                      ]
                    }
                  }
                },
                as: 's',
                in: {
                  sensor_id: '$$s.id_sensor_iot',
                  identificador_hardware: '$$s.identificador_hardware',
                  mac_address: '$$s.mac_address',
                  tipo_sensor: '$$s.tipo_sensor',
                  frecuencia_muestreo_seg: '$$s.frecuencia_muestreo_seg',
                  estado_conexion: '$$s.estado_conexion'
                }
              }
            }
          }
        }
      },

      alertas_recientes: {
        $slice: [
          {
            $map: {
              input: {
                $sortArray: {
                  input: '$alerts',
                  sortBy: {
                    fecha_generacion: -1
                  }
                }
              },
              as: 'a',
              in: {
                alerta_id: '$$a._id',
                fecha_generacion: '$$a.fecha_generacion',
                mensaje: '$$a.mensaje',
                estado: '$$a.estado'
              }
            }
          },
          5
        ]
      },

      resumen: {
        cantidad_paneles: {
          size:'panels'
        },
        cantidad_sensores: {
          size:'sensors'
        },
        cantidad_alertas: {
          size:'alerts'
        }
      }
    }
  },
  writeTo('instalaciones')
]);

// ================================================================
// 13. MEDICIONES
// Bucketing Pattern: agrupacion por sensor y hora.
// Computed Pattern: promedios y cantidad de lecturas.
// ================================================================

print('13/14 - Construyendo mediciones agrupadas por sensor y hora');

run('Medicion', [
  {
    $set: {
      fechaDate: asDate('$timestamp_registro')
    }
  },
  {
    $match: {
      fechaDate: {
        $ne: null
      }
    }
  },
  {
    $lookup: {
      from: SRC.Sensor,
      localField: 'id_sensor_iot',
      foreignField: 'id_sensor_iot',
      as: 's'
    }
  },
  {
    unwind:'s'
  },
  {
    $lookup: {
      from: SRC.Panel,
      localField: 's.id_panel_solar',
      foreignField: 'id_panel_solar',
      as: 'p'
    }
  },
  {
    unwind:'p'
  },
  {
    $set: {
      hora_inicio: {
        $dateTrunc: {
          date: '$fechaDate',
          unit: 'hour'
        }
      }
    }
  },
  {
    $group: {
      _id: {
        sensor_id: '$id_sensor_iot',
        hora: '$hora_inicio'
      },

      sensor_id: {
        first:'id_sensor_iot'
      },
      panel_id: {
        first:'p.id_panel_solar'
      },
      instalacion_id: {
        first:'p.id_instalacion'
      },
      hora_inicio: {
        first:'hora_inicio'
      },

      lecturas: {
        $push: {
          medicion_id: '$id_medicion',
          timestamp: '$fechaDate',
          voltaje_v: '$voltaje_v',
          corriente_a: '$corriente_a',
          temperatura_celda_c: '$temperatura_celda_c',
          irradiancia_w_m2: '$irradiancia_w_m2'
        }
      },

      cantidad_lecturas: {
        $sum: 1
      },
      voltaje_promedio: {
        avg:'voltaje_v'
      },
      corriente_promedio: {
        avg:'corriente_a'
      },
      irradiancia_promedio: {
        avg:'irradiancia_w_m2'
      }
    }
  },
  {
    $project: {
      _id: {
        $concat: [
          {
            toString:'_id.sensor_id'
          },
          '_',
          {
            $dateToString: {
              date: '$_id.hora',
              format: '%Y%m%d%H'
            }
          }
        ]
      },

      sensor_id: 1,
      panel_id: 1,
      instalacion_id: 1,
      hora_inicio: 1,
      lecturas: 1,

      resumen: {
        cantidad_lecturas: '$cantidad_lecturas',
        voltaje_promedio: '$voltaje_promedio',
        corriente_promedio: '$corriente_promedio',
        irradiancia_promedio: '$irradiancia_promedio',
        temperatura_promedio: {
          avg:"lecturas.temperatura_celda_c"
        }
      }
    }
  },
  writeTo('mediciones')
]);

// ================================================================
// 14. CONSUMOS DE ENERGIA
// Bucketing Pattern: agrupacion por instalacion y dia.
// Computed Pattern: energia total y promedio.
// ================================================================

print('14/14 - Construyendo consumos agrupados por instalacion y dia');

run('Consumo', [
  {
    $set: {
      fechaDate: asDate('$fecha_hora')
    }
  },
  {
    $match: {
      fechaDate: {
        $ne: null
      }
    }
  },
  {
    $group: {
      _id: {
        instalacion_id: '$id_instalacion',
        dia: {
          $dateTrunc: {
            date: '$fechaDate',
            unit: 'day'
          }
        }
      },

      instalacion_id: {
        first:'id_instalacion'
      },
      dia: {
        $first: {
          $dateTrunc: {
            date: '$fechaDate',
            unit: 'day'
          }
        }
      },

      registros: {
        $push: {
          consumo_id: '$id_consumo',
          fecha_hora: '$fechaDate',
          intervalo_min: '$intervalo_min',
          energia_consumida_kwh: '$energia_consumida_kwh'
        }
      },

      cantidad_registros: {
        $sum: 1
      },
      energia_total_kwh: {
        sum:'energia_consumida_kwh'
      },
      energia_promedio_kwh: {
        avg:'energia_consumida_kwh'
      }
    }
  },
  {
    $project: {
      _id: {
        $concat: [
          {
            toString:'_id.instalacion_id'
          },
          '_',
          {
            $dateToString: {
              date: '$_id.dia',
              format: '%Y%m%d'
            }
          }
        ]
      },

      instalacion_id: 1,
      dia: 1,
      registros: 1,

      resumen: {
        cantidad_registros: '$cantidad_registros',
        energia_total_kwh: '$energia_total_kwh',
        energia_promedio_kwh: '$energia_promedio_kwh'
      }
    }
  },
  writeTo('consumos_energia')
]);

print('Transformacion terminada. Se generaron/actualizaron las 14 colecciones finales.');

print('IMPORTANTE: revisar conteos y documentos antes de eliminar colecciones stg_.');
```

***Luego de tener nuestras 14 collections definidas creamos un nuevo Scripts para validar que están correctamente subidos en MongoDB Compass***

```Javascript
const finales = [
  'roles',
  'usuarios',
  'clientes',
  'tarifas',
  'factores_emision',
  'modelos_panel',
  'repuestos',
  'instalaciones',
  'mediciones',
  'consumos_energia',
  'anomalias',
  'alertas',
  'incidencias',
  'ordenes_mantenimiento'
];

// ================================================================
// 1. CONTEO DE DOCUMENTOS
// ================================================================

print('\n=== CONTEO DE COLECCIONES FINALES ===');

finales.forEach(nombre => {
  print(
    nombre + ': ' +
    db.getCollection(nombre).countDocuments()
  );
});

// ================================================================
// 2. VALIDACION DE REFERENCIAS
// ================================================================

print('\n=== VALIDACIONES DE REFERENCIAS ===');

print(
  'Usuarios sin rol embebido: ' +
  db.usuarios.countDocuments({
    rol: {
      $exists: false
    }
  })
);

print(
  'Instalaciones sin cliente embebido: ' +
  db.instalaciones.countDocuments({
    cliente: {
      $exists: false
    }
  })
);

print(
  'Paneles sin modelo dentro de instalaciones: ' +
  db.instalaciones.countDocuments({
    'paneles.modelo': {
      $exists: false
    }
  })
);

print(
  'Anomalias sin instalacion_id: ' +
  db.anomalias.countDocuments({
    instalacion_id: {
      $exists: false
    }
  })
);

print(
  'Alertas sin anomalia embebida: ' +
  db.alertas.countDocuments({
    'anomalia.anomalia_id': {
      $exists: false
    }
  })
);

print(
  'Incidencias sin instalacion_id: ' +
  db.incidencias.countDocuments({
    instalacion_id: {
      $exists: false
    }
  })
);

// ================================================================
// 3. MUESTRAS DE DOCUMENTOS
// ================================================================

print('\n=== MUESTRAS ===');

print('\nDocumento de usuario:');
printjson(
  db.usuarios.findOne()
);

print('\nDocumento de instalacion:');
printjson(
  db.instalaciones.findOne()
);

print('\nDocumento de orden de mantenimiento:');
printjson(
  db.ordenes_mantenimiento.findOne()
);

// ================================================================
// 4. MENSAJE FINAL
// ================================================================

print('\n=== VALIDACION FINALIZADA ===');

print(
  'No elimines las colecciones stg_ hasta revisar estos resultados ' +
  'y comparar conteos con SQL Server.'
);
```

## 4.4. Consultas

En esta sección se presentan las consultas desarrolladas para validar el funcionamiento y demostrar las capacidades de la solución propuesta, utilizando bases de datos relacionales y no relacionales. Se consideran operaciones de búsqueda, filtrado, combinación y análisis de datos, así como procedimientos almacenados, funciones, disparadores (triggers) y técnicas de optimización del rendimiento. Cada consulta responde a un objetivo específico del sistema y permite evidenciar la correcta gestión y explotación de la información. A continuación, se detallan las consultas correspondientes a cada tipo de base de datos.

### 4.4.1. Consultas para la base de datos relacional

#### Cuadro resumen de consultas e implementaciones

| Nº | Consulta o implementación | Objetivo dentro de SolarPulse | Tablas / Vistas involucradas |
|---|---|---|---|
| 1 | SELECT + WHERE | Consultar las instalaciones registradas por estado o ubicación. | Instalacion |
| 2 | INNER JOIN | Mostrar los paneles asociados a cada instalación. | Instalacion, Panel_Solar |
| 3 | LEFT JOIN | Identificar paneles que todavía no tienen sensores asociados. | Panel_Solar, Sensor_iot |
| 4 | GROUP BY + COUNT | Contabilizar los paneles registrados por instalación. | Instalacion, Panel_Solar |
| 5 | GROUP BY + HAVING | Mostrar instalaciones que superan una cantidad determinada de incidencias. | Instalacion, vw_Incidencia_Instalacion |
| 6 | Subconsulta escalar | Obtener mediciones superiores al promedio general de temperatura. | Medicion |
| 7 | EXISTS / NOT EXISTS | Encontrar instalaciones que tienen o no tienen incidencias. | Instalacion, vw_Incidencia_Instalacion |
| 8 | TOP + ORDER BY | Consultar los paneles con mayor temperatura registrada. | Panel_Solar, Sensor_iot, Medicion |
| 9 | UNION | Unificar registros de incidencias y alertas, si ambas entidades están separadas. | Incidencia, Alerta |
| 10 | CASE | Clasificar mediciones según niveles de temperatura o rendimiento. | Medicion |
| 11 | Funciones de agregación | Calcular generación promedio, máxima y mínima por instalación. | Instalacion, Panel_Solar, Sensor_iot, Medicion |
| 12 | Procedimiento almacenado | Consultar el historial de mediciones de una instalación mediante un parámetro. | Medicion, Sensor_iot, Panel_Solar |
| 13 | Procedimiento con HAVING y subconsultas | Generar un reporte de instalaciones con mayor número de incidencias. | Instalacion, vw_Incidencia_Instalacion |
| 14 | Procedimiento con IF-ELSE y TRY-CATCH | Validar una orden de mantenimiento antes de registrarla. | Incidencia, Tecnico, Orden_mantenimiento |
| 15 | Función definida por el usuario | Calcular el rendimiento o porcentaje de eficiencia de un panel. | Panel_Solar, Modelo_panel, Sensor_iot, Medicion |
| 16 | Trigger | Registrar en una tabla histórica los cambios de estado de una incidencia. | Incidencia, Historial_estado_incidencia |
| 17 | Transacción | Registrar una actividad de mantenimiento y sus repuestos; confirmar o revertir los cambios. | Actividad_mantenimiento, Detalle_presupuesto, Repuesto |
| 18 | Índices y análisis de rendimiento | Optimizar una consulta frecuente de mediciones y comparar su plan de ejecución. | Medicion |

#### Detalle de consultas para la base de datos relacional

##### N.º 1: SELECT + WHERE

- **Objetivo dentro de SolarPulse:** Consultar las instalaciones registradas por estado o ubicación.
- **Justificación de validación:** Permite a los operadores filtrar rápidamente las sedes que se encuentran activas (Operativa) o ubicadas dentro de la jurisdicción de Lima para el monitoreo diario.

```sql
SELECT *
FROM Instalacion
WHERE estado_operativo = 'Operativa'
   OR direccion LIKE N'%Lima%';
```

##### N.º 2: INNER JOIN

- **Objetivo dentro de SolarPulse:** Mostrar los paneles asociados a cada instalación.
- **Justificación de validación:** Relaciona mediante clave foránea cada planta o residencia con el inventario físico de módulos fotovoltaicos instalados en ella.

```sql
SELECT *
FROM Instalacion i
INNER JOIN Panel_Solar p
    ON p.id_instalacion = i.id_instalacion;
```

##### N.º 3: LEFT JOIN

- **Objetivo dentro de SolarPulse:** Identificar paneles que todavía no tienen sensores asociados.
- **Justificación de validación:** Detecta módulos fotovoltaicos registrados en el sistema a los que aún falta instalarles o vincularles su nodo de telemetría IoT (id_sensor_iot IS NULL).

```sql
SELECT *
FROM Panel_Solar p
LEFT JOIN Sensor_iot s
    ON s.id_panel_solar = p.id_panel_solar
WHERE s.id_sensor_iot IS NULL;
```

##### N.º 4: GROUP BY + COUNT

- **Objetivo dentro de SolarPulse:** Contabilizar los paneles registrados por instalación.
- **Justificación de validación:** Resume el tamaño del parque solar de cada sede mediante agregación, incluyendo instalaciones recién creadas que aún tengan 0 paneles gracias al uso de LEFT JOIN.

```sql
SELECT i.nombre,
       COUNT(p.id_panel_solar) AS total_paneles
FROM Instalacion i
LEFT JOIN Panel_Solar p
    ON p.id_instalacion = i.id_instalacion
GROUP BY i.id_instalacion, i.nombre;
```

##### N.º 5: GROUP BY + HAVING

- **Objetivo dentro de SolarPulse:** Mostrar instalaciones que superan una cantidad determinada de incidencias.
- **Justificación de validación:** Filtra sobre datos agrupados para identificar plantas críticas con alta recurrencia de fallas operativas (más de 3 incidencias acumuladas).

```sql
SELECT i.nombre,
       COUNT(*) AS total_incidencias
FROM Instalacion i
JOIN vw_Incidencia_Instalacion v
    ON v.id_instalacion = i.id_instalacion
GROUP BY i.id_instalacion, i.nombre
HAVING COUNT(*) > 3;
```

##### N.º 6: Subconsulta escalar

- **Objetivo dentro de SolarPulse:** Obtener mediciones superiores al promedio general de temperatura.
- **Justificación de validación:** Evalúa dinámicamente la media térmica histórica de todas las celdas y aísla las lecturas que están por encima de lo habitual para prevenir sobrecalentamientos.

```sql
SELECT *
FROM Medicion
WHERE temperatura_celda_c >
      (SELECT AVG(temperatura_celda_c) FROM Medicion);
```

##### N.º 7: EXISTS / NOT EXISTS

- **Objetivo dentro de SolarPulse:** Encontrar instalaciones que tienen o no tienen incidencias.
- **Justificación de validación:** Separa eficientemente las instalaciones que han presentado eventos de falla de aquellas que mantienen operación continua sin incidentes reportados.

```sql
-- Instalaciones que sí registran incidencias
SELECT *
FROM Instalacion i
WHERE EXISTS (
    SELECT 1
    FROM vw_Incidencia_Instalacion v
    WHERE v.id_instalacion = i.id_instalacion
);

-- Instalaciones sin ninguna incidencia registrada
SELECT *
FROM Instalacion i
WHERE NOT EXISTS (
    SELECT 1
    FROM vw_Incidencia_Instalacion v
    WHERE v.id_instalacion = i.id_instalacion
);
```

##### N.º 8: TOP + ORDER BY

- **Objetivo dentro de SolarPulse:** Consultar los paneles con mayor temperatura registrada.
- **Justificación de validación:** Ordena de mayor a menor las lecturas térmicas y extrae el ranking de los 10 registros más calientes para priorizar inspecciones de termografía.

```sql
SELECT TOP 10 *
FROM Panel_Solar p
JOIN Sensor_iot s
    ON s.id_panel_solar = p.id_panel_solar
JOIN Medicion m
    ON m.id_sensor_iot = s.id_sensor_iot
ORDER BY m.temperatura_celda_c DESC;
```

##### N.º 9: UNION

- **Objetivo dentro de SolarPulse:** Unificar registros de incidencias y alertas, si ambas entidades están separadas.
- **Justificación de validación:** Consolida en una sola bandeja cronológica de auditoría tanto las alertas automáticas emitidas por los sensores como los tickets de incidencia abiertos.

```sql
SELECT 'Incidencia' AS origen,
       id_incidencia AS id,
       titulo AS detalle,
       fecha_apertura AS fecha
FROM Incidencia
UNION
SELECT 'Alerta',
       id_alerta,
       mensaje,
       fecha_generacion
FROM Alerta;
```

##### N.º 10: CASE

- **Objetivo dentro de SolarPulse:** Clasificar mediciones según niveles de temperatura o rendimiento.
- **Justificación de validación:** Transforma valores numéricos crudos de telemetría (temperatura_celda_c) en etiquetas de estado operativo (Normal, Alta, Crítica) comprensibles en el dashboard.

```sql
SELECT *,
       CASE
           WHEN temperatura_celda_c IS NULL THEN 'Sin dato'
           WHEN temperatura_celda_c < 50 THEN 'Normal'
           WHEN temperatura_celda_c < 70 THEN 'Alta'
           ELSE 'Crítica'
       END AS nivel_temperatura
FROM Medicion;
```

##### N.º 11: Funciones de agregación

- **Objetivo dentro de SolarPulse:** Calcular generación promedio, máxima y mínima por instalación.
- **Justificación de validación:** Calcula la potencia eléctrica instantánea (P=VI) a partir del voltaje y corriente de los sensores, obteniendo los indicadores clave de rendimiento energético por sede.

```sql
SELECT i.nombre,
       AVG(m.voltaje_v * m.corriente_a) AS potencia_prom,
       MAX(m.voltaje_v * m.corriente_a) AS potencia_max,
       MIN(m.voltaje_v * m.corriente_a) AS potencia_min
FROM Instalacion i
JOIN Panel_Solar p
    ON p.id_instalacion = i.id_instalacion
JOIN Sensor_iot s
    ON s.id_panel_solar = p.id_panel_solar
JOIN Medicion m
    ON m.id_sensor_iot = s.id_sensor_iot
GROUP BY i.id_instalacion, i.nombre;
```

##### N.º 12: Procedimiento almacenado

- **Objetivo dentro de SolarPulse:** Consultar el historial de mediciones de una instalación mediante un parámetro.
- **Justificación de validación:** Encapsula la consulta de trazabilidad energética permitiendo al backend solicitar todas las lecturas de cualquier sede enviando únicamente su @id_instalacion.

```sql
CREATE PROCEDURE sp_historial_mediciones
    @id_instalacion INT
AS
SELECT *
FROM Medicion m
JOIN Sensor_iot s
    ON s.id_sensor_iot = m.id_sensor_iot
JOIN Panel_Solar p
    ON p.id_panel_solar = s.id_panel_solar
WHERE p.id_instalacion = @id_instalacion
ORDER BY m.timestamp_registro DESC;

GO

EXEC sp_historial_mediciones 1;
```

##### N.º 13: Procedimiento con HAVING y subconsultas

- **Objetivo dentro de SolarPulse:** Generar un reporte de instalaciones con mayor número de incidencias.
- **Justificación de validación:** Automatiza el reporte gerencial comparando el total de fallas de cada instalación contra el promedio general de incidencias de toda la red monitoreada.

```sql
CREATE PROCEDURE sp_reporte_instalaciones_incidencias
AS
SELECT i.nombre,
       COUNT(*) AS total_incidencias
FROM Instalacion i
JOIN vw_Incidencia_Instalacion v
    ON v.id_instalacion = i.id_instalacion
GROUP BY i.id_instalacion, i.nombre
HAVING COUNT(*) >= (
    SELECT AVG(CAST(t.c AS DECIMAL(10,2)))
    FROM (
        SELECT COUNT(*) AS c
        FROM vw_Incidencia_Instalacion
        GROUP BY id_instalacion
    ) AS t
)
ORDER BY total_incidencias DESC;

GO

EXEC sp_reporte_instalaciones_incidencias;
```

##### N.º 14: Procedimiento con IF-ELSE y TRY-CATCH

- **Objetivo dentro de SolarPulse:** Validar una orden de mantenimiento antes de registrarla.
- **Justificación de validación:** Garantiza las reglas de negocio antes de insertar la orden: verifica que la incidencia exista y no esté resuelta/cerrada, y comprueba que el técnico asignado esté activo, capturando cualquier excepción con TRY-CATCH.

```sql
CREATE PROCEDURE sp_registrar_orden_mantenimiento
AS
BEGIN TRY
    IF NOT EXISTS (
        SELECT 1
        FROM Incidencia
        WHERE id_incidencia = 1
          AND estado NOT IN ('Resuelta', 'Cerrada')
    )
        THROW 50001, 'Incidencia inexistente o cerrada.', 1;
    ELSE IF NOT EXISTS (
        SELECT 1
        FROM Tecnico
        WHERE id_tecnico = 1
          AND disponibilidad <> 'De baja'
    )
        THROW 50002, 'Técnico inexistente o de baja.', 1;
    ELSE
        INSERT INTO Orden_mantenimiento (
            tipo_mantenimiento,
            fecha_programada,
            id_incidencia,
            id_tecnico
        )
        VALUES (
            'Correctivo',
            GETDATE(),
            1,
            1
        );
END TRY
BEGIN CATCH
    SELECT ERROR_MESSAGE() AS error;
END CATCH;

GO

EXEC sp_registrar_orden_mantenimiento;
```

##### N.º 15: Función definida por el usuario

- **Objetivo dentro de SolarPulse:** Calcular el rendimiento o porcentaje de eficiencia de un panel.
- **Justificación de validación:** Implementa una función de tabla en línea que contrasta la potencia real generada (VI) frente a la potencia teórica esperada según la ficha técnica del modelo (potencia_nominal_w) y la irradiancia solar recibida (irradiancia_w_m2).

```sql
CREATE FUNCTION fn_eficiencia_panel()
RETURNS TABLE
AS
RETURN (
    SELECT p.id_panel_solar,
           p.codigo_serie,
           CAST(
               100.0 * SUM(m.voltaje_v * m.corriente_a)
               / NULLIF(
                   SUM(
                       mp.potencia_nominal_w
                       * m.irradiancia_w_m2 / 1000.0
                   ),
                   0
                 ) AS DECIMAL(6,2)
           ) AS eficiencia_pct
    FROM Panel_Solar p
    JOIN Modelo_panel mp
        ON mp.id_modelo_panel = p.id_modelo_panel
    JOIN Sensor_iot s
        ON s.id_panel_solar = p.id_panel_solar
    JOIN Medicion m
        ON m.id_sensor_iot = s.id_sensor_iot
    WHERE m.irradiancia_w_m2 > 0
    GROUP BY p.id_panel_solar, p.codigo_serie
);

GO

SELECT *
FROM dbo.fn_eficiencia_panel();
```

##### N.º 16: Trigger

- **Objetivo dentro de SolarPulse:** Registrar en una tabla histórica los cambios de estado de una incidencia.
- **Justificación de validación:** Audita automáticamente cada transición de estado de un ticket (por ejemplo, de Abierta a En diagnostico), guardando el estado anterior, el nuevo y la marca de tiempo exacta sin intervención manual.

```sql
SELECT TOP 0
       id_incidencia,
       estado AS estado_anterior,
       estado AS estado_nuevo,
       GETDATE() AS fecha_cambio
INTO Historial_estado_incidencia
FROM Incidencia;

GO

CREATE TRIGGER trg_incidencia_cambio_estado
ON Incidencia
AFTER UPDATE
AS
INSERT INTO Historial_estado_incidencia
SELECT i.id_incidencia,
       d.estado,
       i.estado,
       GETDATE()
FROM inserted i
JOIN deleted d
    ON d.id_incidencia = i.id_incidencia
WHERE i.estado <> d.estado;

GO

UPDATE Incidencia
SET estado = 'En diagnostico'
WHERE id_incidencia = 1;
```

##### N.º 17: Transacción

- **Objetivo dentro de SolarPulse:** Registrar una actividad de mantenimiento y sus repuestos; confirmar o revertir los cambios.
- **Justificación de validación:** Asegura la atomicidad (ACID) en las operaciones de campo: registra la tarea del técnico, agrega el repuesto al presupuesto de la orden y descuenta el inventario en Repuesto como una sola unidad lógica; si algún paso falla, ROLLBACK revierte todo para no descuadrar el stock.

```sql
BEGIN TRY
    BEGIN TRANSACTION;

    INSERT INTO Actividad_mantenimiento (
        descripcion_tarea,
        tiempo_estimado_min,
        id_orden_manten,
        id_tecnico
    )
    VALUES (
        N'Reemplazo de componente',
        60,
        1,
        1
    );

    INSERT INTO Detalle_presupuesto (
        cantidad,
        precio_unitario,
        id_orden_manten,
        id_repuesto
    )
    SELECT 2,
           costo_unitario_estandar,
           1,
           id_repuesto
    FROM Repuesto
    WHERE id_repuesto = 1;

    UPDATE Repuesto
    SET stock_actual = stock_actual - 2
    WHERE id_repuesto = 1;

    COMMIT TRANSACTION;
END TRY
BEGIN CATCH
    ROLLBACK TRANSACTION;
    SELECT ERROR_MESSAGE() AS error;
END CATCH;

GO
```

##### N.º 18: Índices y análisis de rendimiento

- **Objetivo dentro de SolarPulse:** Optimizar una consulta frecuente de mediciones y comparar su plan de ejecución.
- **Justificación de validación:** Dado que la tabla Medicion almacena series temporales de alta frecuencia (BIGINT), la creación del índice no agrupado IX_Medicion_sensor_fecha con columnas incluidas (INCLUDE) evita el escaneo completo de tabla (Clustered Index Scan) y permite resolver las búsquedas por rango de fechas mediante un Index Seek directo.

```sql
-- ANTES (activa el plan de ejecución real con Ctrl+M y compara)
SELECT *
FROM Medicion
WHERE id_sensor_iot = 1
  AND timestamp_registro
      BETWEEN '2026-01-01' AND '2026-01-31'
ORDER BY timestamp_registro;

-- CREACIÓN DEL ÍNDICE
CREATE NONCLUSTERED INDEX IX_Medicion_sensor_fecha
ON Medicion (
    id_sensor_iot,
    timestamp_registro
)
INCLUDE (
    voltaje_v,
    corriente_a,
    temperatura_celda_c,
    irradiancia_w_m2
);

-- DESPUÉS
SELECT *
FROM Medicion
WHERE id_sensor_iot = 1
  AND timestamp_registro
      BETWEEN '2026-01-01' AND '2026-01-31'
ORDER BY timestamp_registro;

GO
```

### 4.4.2. Consultas para la base de datos no relacional


Las siguientes consultas corresponden a operaciones implementadas en MongoDB para validar los patrones de modelado documental y la capacidad de recuperación de información de SolarPulse IoT.

#### Patrón Embebido (Embedding)

- **Objetivo:** Consultar las instalaciones filtrando directamente dentro del arreglo embebido `paneles` para encontrar aquellos módulos que tengan una orientación `"Norte"` y un estado `"Óptimo"`.

**SCRIPT DE CONSULTA REALIZADO**

```Mongodb shell
// Completar con el script ejecutado en MongoDB.

use("SolarPulseIoT");

db.instalaciones.find(
  {
    paneles: {
      $elemMatch: {
        orientacion: "Norte",
        estado: "Optimo"
      }
    }
  },
  {
    nombre: 1,
    "paneles.$": 1
  }
);
```

**RESULTADO OBTENIDO**

<!-- Completar con el resultado obtenido de la ejecución. -->

![Imagen resultado patron embedding](assets/Chapter-4/patron_embedding.png)


#### Patrón Referencia (Referencing)

- **Objetivo:** Consultar los usuarios del sistema y utilizar `$lookup` para traer dinámicamente los datos completos del cliente al que hacen referencia mediante `cliente_id`.

**SCRIPT DE CONSULTA REALIZADO**

```mongodb shell
// Completar con el script ejecutado en MongoDB.

use("SolarPulseIoT");

db.usuarios.aggregate([
  {
    $lookup: {
      from: "clientes",
      localField: "cliente_id",
      foreignField: "_id",
      as: "detalles_cliente"
    }
  },
  {
    $project: {
      nombre_completo: 1,
      email: 1,
      razon_social_cliente: {
        $arrayElemAt: ["$detalles_cliente.razon_social", 0]
      },
      nro_documento_cliente: {
        $arrayElemAt: ["$detalles_cliente.nro_documento", 0]
      }
    }
  }
]);
```

**RESULTADO OBTENIDO**

<!-- Completar con el resultado obtenido de la ejecución. -->

![Imagen resultado patron referencing](assets/Chapter-4/patron_referencing.png)


#### Patrón Referencia Extendida (Extended Reference)

- **Objetivo:** Consultar las instalaciones aprovechando el campo duplicado `cliente` (`cliente_id` y `razon_social`) embebido directamente en la colección, evitando realizar un `$lookup` costoso hacia la colección de clientes.

**SCRIPT DE CONSULTA REALIZADO**

```mongodb shell
// Completar con el script ejecutado en MongoDB.

use("SolarPulseIoT");

db.instalaciones.find(
  {
    "cliente.razon_social":
      "Industrias Metalmecánicas VES S.A.C."
  },
  {
    nombre: 1,
    direccion: 1,
    "cliente.razon_social": 1
  }
);
```

**RESULTADO OBTENIDO**

<!-- Completar con el resultado obtenido de la ejecución. -->
![Imagen resultado patron extended reference](assets/Chapter-4/patron_extended_reference.png)

#### Patrón Subconjunto (Subset)

- **Objetivo:** Consultar aquellas instalaciones que contienen alertas dentro de su arreglo acotado `alertas_recientes`, el cual limita el historial a los elementos más relevantes en el documento principal, filtrando específicamente las que tengan estado `"No leida"`.

**SCRIPT DE CONSULTA REALIZADO**

```mongodb shell
// Completar con el script ejecutado en MongoDB.

use("SolarPulseIoT");

db.instalaciones.aggregate([
  {
    $match: {
      "alertas_recientes.estado": "No leida"
    }
  },
  {
    $project: {
      nombre: 1,
      alertas_no_leidas: {
        $filter: {
          input: "$alertas_recientes",
          as: "alerta",
          cond: {
            $eq: ["$$alerta.estado", "No leida"]
          }
        }
      }
    }
  }
]);
```

**RESULTADO OBTENIDO**

<!-- Completar con el resultado obtenido de la ejecución. -->
![Imagen resultado patron subset](assets/Chapter-4/patron_subset.png)

#### Consulta con Bucket Pattern ($unwind)

- **Objetivo:** Desglosar el arreglo de lecturas de la colección de mediciones para analizar de forma individual los valores de voltaje y temperatura de celda.

**SCRIPT DE CONSULTA REALIZADO**

```mongodb shell
// Completar con el script ejecutado en MongoDB.

use("SolarPulseIoT");

db.mediciones.aggregate([
  {
    $unwind: "$lecturas"
  },
  {
    $project: {
      _id: 0,
      sensor_id: 1,
      panel_id: 1,
      instalacion_id: 1,
      timestamp_registro: "$lecturas.timestamp_registro",
      voltaje_v: "$lecturas.voltaje_v",
      temperatura_celda_c: "$lecturas.temperatura_celda_c"
    }
  },
  {
    $sort: {
      timestamp_registro: 1
    }
  }
]);
```

**RESULTADO OBTENIDO**

<!-- Completar con el resultado obtenido de la ejecución. -->
![Imagen resultado patron bucket](assets/Chapter-4/consulta_bucket.png)

#### Consulta de agregación con agrupación ($group)

- **Objetivo:** Calcular el costo total promedio y máximo de las órdenes de mantenimiento registradas en el sistema.

**SCRIPT DE CONSULTA REALIZADO**

```mongodb shell
// Completar con el script ejecutado en MongoDB.

use("SolarPulseIoT");

// 1. Obtener una orden existente como plantilla
const plantilla = db.ordenes_mantenimiento.findOne();

if (!plantilla) {
  throw new Error(
    "No existe una orden de mantenimiento para usar como plantilla."
  );
}

// 2. Definir los costos de prueba
const costosPrueba = [
  {
    mano_obra: 500,
    materiales_repuestos: 300,
    adicional_viaticos: 50,
    costo_total: 850
  },
  {
    mano_obra: 700,
    materiales_repuestos: 400,
    adicional_viaticos: 100,
    costo_total: 1200
  },
  {
    mano_obra: 400,
    materiales_repuestos: 200,
    adicional_viaticos: 50,
    costo_total: 650
  }
];

// 3. Crear documentos nuevos a partir de la plantilla
const documentosPrueba = costosPrueba.map((costo, i) => {
  const orden = structuredClone(plantilla);

  // Identificador nuevo para no reemplazar la orden original
  orden._id = new ObjectId();

  // Marcador para identificar y eliminar los datos de prueba
  orden.es_dato_prueba = true;
  orden.nombre_prueba = "Consulta 6 - Orden " + (i + 1);

  // Actualizar los valores del costo
  orden.costo.mano_obra = costo.mano_obra;
  orden.costo.materiales_repuestos = costo.materiales_repuestos;
  orden.costo.adicional_viaticos = costo.adicional_viaticos;
  orden.costo.costo_total = costo.costo_total;

  return orden;
});

// 4. Insertar los documentos
db.ordenes_mantenimiento.insertMany(documentosPrueba);

// 5. Verificar las órdenes de prueba
db.ordenes_mantenimiento.find(
  { es_dato_prueba: true },
  {
    nombre_prueba: 1,
    "costo.mano_obra": 1,
    "costo.materiales_repuestos": 1,
    "costo.adicional_viaticos": 1,
    "costo.costo_total": 1
  }
);

// 6. Ejecutar la consulta con los datos de prueba para validarla.

use("SolarPulseIoT");

db.ordenes_mantenimiento.aggregate([
  {
    $match: {
      es_dato_prueba: true,
      "costo.costo_total": {
        $type: "number"
      }
    }
  },
  {
    $group: {
      _id: null,
      cantidadOrdenes: {
        $sum: 1
      },
      costoPromedioTotal: {
        $avg: "$costo.costo_total"
      },
      costoMaximoTotal: {
        $max: "$costo.costo_total"
      }
    }
  },
  {
    $project: {
      _id: 0,
      cantidadOrdenes: 1,
      costoPromedioTotal: 1,
      costoMaximoTotal: 1
    }
  }
]);
```

**RESULTADO OBTENIDO**

<!-- Completar con el resultado obtenido de la ejecución. -->
![Imagen resultado consulta agregacion](assets/Chapter-4/consulta_agregar_agrupar.png)

#### Consulta con operadores lógicos ($or)

- **Objetivo:** Buscar incidencias que sigan con estado `"Abierta"` y cuya prioridad sea de nivel `"Alta"` o `"Urgente"`.

**SCRIPT DE CONSULTA REALIZADO**

```mongodb shell
// Completar con el script ejecutado en MongoDB.

use("SolarPulseIoT");

db.incidencias.find({
  estado: "Abierta",
  $or: [
    { prioridad: "Alta" },
    { prioridad: "Urgente" }
  ]
});
```

**RESULTADO OBTENIDO**

<!-- Completar con el resultado obtenido de la ejecución. -->
![Imagen resultado consulta operadores lógicos](assets/Chapter-4/consulta_operador_logico.png)

#### Consulta con proyección y ordenamiento (sort)

- **Objetivo:** Listar el tipo de tarifa y su costo por kWh, ordenadas de mayor a menor costo.

**SCRIPT DE CONSULTA REALIZADO**

```mongodb shell
// Completar con el script ejecutado en MongoDB.

use("SolarPulseIoT");

db.tarifas.find(
  {},
  {
    tipo_tarifa: 1,
    costo_kwh: 1,
    "distribuidora.nombre": 1,
    _id: 0
  }
).sort({
  costo_kwh: -1
});
```

**RESULTADO OBTENIDO**

<!-- Completar con el resultado obtenido de la ejecución. -->
![Imagen resultado consulta proteccion y ordenamiento](assets/Chapter-4/consulta_proyectar_ordenar.png)

#### Consulta de conteo total (countDocuments)

- **Objetivo:** Contar la cantidad total de clientes registrados en el sistema.

**SCRIPT DE CONSULTA REALIZADO**

```mongodb shell
// Completar con el script ejecutado en MongoDB.

use("SolarPulseIoT");

db.clientes.countDocuments({});
```

**RESULTADO OBTENIDO**

<!-- Completar con el resultado obtenido de la ejecución. -->
![Imagen resultado consulta de conteo total](assets/Chapter-4/consulta_conteo_total.png)
#### Consulta por coincidencia en objetos embebidos

- **Objetivo:** Consultar los usuarios del sistema que posean el rol de `"Administrador"` consultando directamente el objeto embebido `rol`.

**SCRIPT DE CONSULTA REALIZADO**

```mongodb shell
// Completar con el script ejecutado en MongoDB.

use("SolarPulseIoT");

db.usuarios.find(
  {
    "rol.nombre_rol": "Administrador"
  },
  {
    nombre_completo: 1,
    email: 1,
    "rol.nombre_rol": 1
  }
);
```

**RESULTADO OBTENIDO**

<!-- Completar con el resultado obtenido de la ejecución. -->
![Imagen resultado consulta de coincidencias en embedding](assets/Chapter-4/consulta_coincidence_enbedding.png)


# CONCLUSIONES

- Validación basada en los segmentos objetivo: El diseño y especificación de requerimientos de la plataforma SolarPulse IoT se fundamentaron de manera rigurosa en el análisis de las entrevistas realizadas a los tres segmentos clave (gestores comerciales/industriales, familias residenciales y compradores potenciales). Esto garantizó que entidades como instalaciones, mediciones, alertas y mantenimientos respondan directamente a necesidades reales de monitoreo, auditoría financiera y respuesta ante fallas.
- Normalización e integridad del modelo físico: La transición del modelo conceptual y lógico hacia el diagrama físico normalizado permitió eliminar la redundancia de datos y estructurar adecuadamente las relaciones mediante claves primarias y foráneas. Este proceso asegura la coherencia transaccional y la trazabilidad de operaciones críticas como la asignación de repuestos, órdenes de trabajo e historial de costos.

Elección estratégica de Microsoft SQL Server: La selección de SQL Server como SGBD relacional proporcionó un motor adecuado para la ingesta masiva de telemetría IoT mediante particionamiento temporal e índices columnares, garantizando tiempos de respuesta eficientes para consultas analíticas y alineándose con los estándares técnicos y académicos del proyecto.


<div style="page-break-before: always;"></div>


# BIBLIOGRAFÍA

- Wiley Online Library. (2025). Intelligent maintenance approaches for improving photovoltaic performance. Solar RRL. https://onlinelibrary.wiley.com/doi/full/10.1002/solr.202500289
- SurgePV. (2026, mayo 3). Predictive maintenance solar 2026: AI, IoT & cost reduction. https://www.surgepv.com/blog/predictive-maintenance-solar
- IEOM Society. (2025). A hybrid cost-optimized maintenance strategy for solar-wind systems. Proceedings of the International Conference on Industrial Engineering and Operations Management, París. https://ieomsociety.org/proceedings/paris2025/374.pdf 
- DataIntelo. (2025). Solar performance monitoring market research report 2033. https://dataintelo.com/report/solar-performance-monitoring-market
- Coupal, D. y Alger, K. W. (2019a, 14 de febrero). Building with patterns: The computed pattern. MongoDB Blog. https://www.mongodb.com/company/blog/building-with-patterns-the-computed-pattern
- Coupal, D. y Alger, K. W. (2019b, 28 de febrero). Building with patterns: The subset pattern. MongoDB Blog. https://www.mongodb.com/company/blog/building-with-patterns-the-subset-pattern
- Coupal, D. y Alger, K. W. (2019c, 7 de marzo). Building with patterns: The extended reference pattern. MongoDB Blog. https://www.mongodb.com/company/blog/building-with-patterns-the-extended-reference-pattern
- Coupal, D. y Alger, K. W. (2019d, 26 de abril). Building with patterns: A summary. MongoDB Blog. https://www.mongodb.com/company/blog/building-with-patterns-a-summary
- Coupal, D., Desmarets, P. y Hoberman, S. (2023). MongoDB data modeling and schema design. Technics Publications.
- MongoDB, Inc. (s. f.-a). About time series data. MongoDB Database Manual. Recuperado el 1 de noviembre de 2026, de https://www.mongodb.com/docs/manual/core/timeseries/timeseries-bucketing/
- MongoDB, Inc. (s. f.-b). Best practices for data modeling. MongoDB Database Manual. Recuperado el 1 de noviembre de 2026, de https://www.mongodb.com/docs/manual/data-modeling/concepts/embedding-vs-references/
- MongoDB, Inc. (s. f.-c). Group data with the bucket pattern. MongoDB Database Manual. Recuperado el 1 de noviembre de 2026, de https://www.mongodb.com/docs/manual/data-modeling/design-patterns/group-data/bucket-pattern/
- MongoDB, Inc. (s. f.-d). Model monetary data. MongoDB Database Manual. Recuperado el 1 de noviembre de 2026, de https://www.mongodb.com/docs/manual/tutorial/model-monetary-data/
- MongoDB, Inc. (s. f.-e). MongoDB limits and thresholds. MongoDB Database Manual. Recuperado el 1 de noviembre de 2026, de https://www.mongodb.com/docs/manual/reference/limits/
- MongoDB, Inc. (s. f.-f). Reduce the number of collections. MongoDB Database Manual. Recuperado el 1 de noviembre de 2026, de https://www.mongodb.com/docs/manual/data-modeling/design-antipatterns/reduce-collections/
- MongoDB, Inc. (s. f.-g). Schema design anti-patterns. MongoDB Database Manual. Recuperado el 1 de noviembre de 2026, de https://www.mongodb.com/docs/manual/data-modeling/design-antipatterns/
- MongoDB, Inc. (s. f.-h). Store polymorphic data. MongoDB Database Manual. Recuperado el 1 de noviembre de 2026, de https://www.mongodb.com/docs/manual/data-modeling/design-patterns/polymorphic-data/polymorphic-schema-pattern/


<div style="page-break-before: always;"></div>


# ANEXOS

- **Anexo 1. Registro del contenido audiovisual creados o implementados en el proyecto**

| Sección | Características del video | Sobre el contenido | Integración y entrega |
| ------- | ------------------------- | ------------------ | --------------------- |
| Entrevistas | <li>Cantidad de videos: 3 <li>Nomenclatura: [upc-pre-202610-1asi0787-15869-Heliosync_Technologie-needfinding-TP1](https://upcedupe-my.sharepoint.com/:v:/g/personal/u20211a574_upc_edu_pe/IQB2TKHHgd5SS7smgDcl8_gSAbugOzUkHHmCIoapTCI5cXs?e=P21PLo&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D) <li>Formato: .mp4 <li>Duración: 17 minutos y 20 segundos. | Se realizó la captura de contenido audiovisual para recopilar los datos o información pertinente necesaria para el desarrollo de nuestra solución de SolarPulse IoT, con la información conseguida de las entrevistas nuestros segmentos objetivos logramos definir y completar nuestra base de datos conforme a las necesidades y requisitos de los usuarios.| Subir el video en YouTube con enlace privado. Incluir en el informe screenshot del video con enlace al mismo. Incluir redacción de introducción a la sección y análisis de cada entrevista, así como el análisis general donde se identifican las variables y los valores representativos a nivel objetivo y subjetivo que servirán de base para la definición de los User Persona. |
| Expo TP1 | <li> Cantidad de videos: 1 <li>Nomenclatura: [upc-pre-202610-1asi0787-15869-Heliosync_Technologie-expo-TP1](https://youtu.be/bYYYLSt_CNA) <li>Formato: .mp4 <li>Duración: 7 minutos y 57 segundos. | La exposición abarca una descripción general de la idea de negocio propuesta, el modelo conceptual (entidades y relaciones), el modelo lógico resultante y el modelo físico implementado, incluyendo tablas y columnas definidas, claves primarias y foráneas, y restricciones básicas aplicadas como NOT NULL, UNIQUE, CHECK y DEFAULT. | Subir el video en YouTube con enlace privado. |
| About the team | <li> Cantidad de videos: 1 <li>Nomenclatura: [upc-pre-202610-1asi0787-15869-Heliosync_Technologie-expo-TP1](https://youtu.be/bYYYLSt_CNA) <li>Formato: .mp4 <li>Duración: 7 minutos y 57 segundos. | Video que resume el proceso de trabajo realizado, incluyendo escenas de sesiones de trabajo real del equipo, complementando con narración (voz en off) del proceso, junto con el testimonio de cada participante describiendo actividades realizadas y logro de outcomes desarrollo de competencias alcanzados. | Subir el video en YouTube con enlace privado. Incluir redacción de introducción a la sección, resumiendo el proceso de trabajo y los logros alcanzados por los miembros del equipo. |



- **Anexo 2. Visualización de los proyectos realizados en GitHub que se van a utilizar.**

Link del reporte: [Reporte](https://github.com/SolarPulse-IoT/SolarPulse_IoT_Report)

Imagen referencial: 

![ScreenShot_Repositorio_Reporte](assets/Chapter-4/Reporte.png)

Link de los Diagramas: [Diagramas de modelado de base de datos](https://github.com/SolarPulse-IoT/SolarPulse_IoT_Diagram_DataBase)

Imagen referencial:

![ScreenShot_Repositorio_DiagramaERD](assets/Chapter-4/Diagramas_base_datos.png)


