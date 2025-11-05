# Pruebas Funcionales Manuales
## HU01: Inicio de sesión seguro para líderes
1. Debe permitir iniciar sesión solo con credenciales correctas.
2. Si las credenciales son inválidas, debe mostrar un mensaje de error claro.
<img width="669" height="345" alt="image" src="https://github.com/user-attachments/assets/112ea0e3-60e0-4621-9c23-05f200d408e8" />
## HU02: Visualización de negociadores asignados
1. Debe mostrar a todos los negociadores asignados para ese lider en especifico.
2. Si no hay negociadores asignados, debe mostrar un mensaje claro que lo muestre.
<img width="1254" height="672" alt="image" src="https://github.com/user-attachments/assets/cca28a47-7869-4bae-a650-4f567913b474" />

## HU03: Evaluaciones pendientes negociadores
1. Verificar conteo de evaluaciones pendientes
2. Validar mensaje cuando no hay pendientes
<img width="1242" height="328" alt="image" src="https://github.com/user-attachments/assets/cbc642c8-312f-4405-bebd-d5159b7ac8cc" />

## HU04: Iniciar evaluación 
1. Verificar opción "Iniciar evaluación" disponible para lideres con sus negociadores asignados.
2. Validar que se carga el formulario de evaluación.
3. Evitar iniciar nueva si ya existe en curso.
<img width="658" height="90" alt="image" src="https://github.com/user-attachments/assets/c48709fe-1776-4d4b-9272-3888fb7924ae" />
<img width="1269" height="885" alt="image" src="https://github.com/user-attachments/assets/c69e4c69-84da-40d3-813a-438d0c231239" />

## HU05: Indicadores negociadores
1. Verificar visualización de indicadores actuales.
2. Validar gráfico de tendencias históricas.
<img width="1223" height="919" alt="image" src="https://github.com/user-attachments/assets/0750af8c-c3aa-456f-a8b7-5a108321466b" />

## HU06: Última evaluación
1. Verificar visualización de la última evaluación.
2. Validar mensaje cuando no hay evaluaciones previas.
<img width="1341" height="668" alt="image" src="https://github.com/user-attachments/assets/0c223800-9d52-40f2-a27e-78726b890d14" />

## HU07: Evaluación del ser
1. Verificar que cada pregunta pueda calificarse de 1 a 5.
2. Validar que no se pueda enviar sin responder todas las preguntas
3. Validar confirmación al guardar evaluación
<img width="771" height="815" alt="image" src="https://github.com/user-attachments/assets/daf3bd78-610a-4641-929b-2efc2629ff60" />

## HU08: Cálculo automático de porcentaje de desempeño
1. Validar si el sistema calcula el porcentaje total.
2. Verificar si el resultado se muestra en pantalla de manera clara y visual.
3. El porcentaje debe almacenarse junto con la evaluación en el histórico.
<img width="508" height="174" alt="image" src="https://github.com/user-attachments/assets/deafe76b-2db0-41a3-9a1e-76af64fba8ff" />

## HU09: Generación de sugerencias automáticas con IA
1. Si el porcentaje es alto, debe sugerir felicitaciones; si es bajo, compromisos.
2. Las sugerencias deben generarse automáticamente mediante IA.
3. Debe permitir descargar el documento con la sugerencia.
<img width="374" height="97" alt="image" src="https://github.com/user-attachments/assets/09d54a74-bdb0-4666-a0d6-66ec4b1ec249" />
<img width="1129" height="76" alt="image" src="https://github.com/user-attachments/assets/b4977c32-6998-4385-b450-0fa394139f5b" />
<img width="1120" height="108" alt="image" src="https://github.com/user-attachments/assets/57e83c1b-8e51-460b-9577-9e5f3fdb3888" />

## HU10: Exportación de evaluación final en PDF
1. Verificar que exista un botón para exportar la evaluación en PDF.
2. El PDF debe contener indicadores, porcentaje y retroalimentación.
<img width="374" height="100" alt="image" src="https://github.com/user-attachments/assets/00240c4a-1505-4376-ac99-6da3cdfa356c" />
<img width="615" height="463" alt="image" src="https://github.com/user-attachments/assets/94c568f2-6366-4003-9cab-d4e55f1317d4" />

## HU11: Dashboard con promedios generales de desempeño
1. El dashboard debe mostrar promedios generales actualizados automáticamente.
2. Debe permitir filtrar por fecha o semestre.
3. La información debe visualizarse en gráficos claros y legibles.
<img width="1252" height="433" alt="image" src="https://github.com/user-attachments/assets/8fce478b-1ebd-45cb-b7b7-bd1a2801664a" />

## HU12: Visualización de indicadores consolidados por líder
1. Verificar que cada líder tenga un bloque de KPIs con el promedio de su equipo.
2. La información debe actualizarse al cambiar de semestre o periodo.
<img width="1271" height="530" alt="image" src="https://github.com/user-attachments/assets/22fad84a-0606-4cb8-ab29-9851d1f54e7b" />

## HU13: Exportación de resultados semestrales en Excel
1. Debe existir un botón para exportar resultados a Excel.
2. Validar que el archivo incluya todos los indicadores y promedios por líder.
<img width="1065" height="220" alt="image" src="https://github.com/user-attachments/assets/8b7f09fb-724c-4bcf-beeb-b0a5a45f1473" />
<img width="1581" height="116" alt="image" src="https://github.com/user-attachments/assets/cd1a748e-d9d4-459a-a86d-75e4447714f9" />

## HU14: Gestión de desempeño semestral consolidado
1. Se debe mostrar un tablero semestral con KPIs agregados de todos los líderes y negociadores.
2. Debe mostrar alertas visuales si el desempeño global está por debajo del objetivo definido.
<img width="1261" height="553" alt="image" src="https://github.com/user-attachments/assets/ef9b6ac8-5aa6-4370-82f5-f06232528670" />

## HU15: Acceso de solo lectura a evaluaciones individuales
1. Debe poder abrir cualquier evaluación sin opción de edición.
2. Si intenta modificar, debe aparecer un mensaje indicando que es solo lectura.
3. El acceso debe estar restringido según su rol de administrador.
<img width="1083" height="831" alt="image" src="https://github.com/user-attachments/assets/11c4bedd-9162-4c1c-855c-250effaccaa8" />

## HU17: Comparación de resultados entre líderes
1. Se debe mostrar un gráfico comparativo de líderes por desempeño.
2. Debe permitir seleccionar el rango de fechas para la comparación.
3. Los datos deben estar ordenados automáticamente de mayor a menor.
<img width="1242" height="478" alt="image" src="https://github.com/user-attachments/assets/29032b04-9723-477a-b52e-31e03a10b225" />

## HU18: Acceso a histórico de evaluaciones y estadísticas generales
1. El histórico debe mostrar todas las evaluaciones previas por líder y negociador.
2. Debe permitir filtrar por fechas, líderes o negociadores.
3. La información debe descargarse en Excel o PDF.
<img width="1124" height="656" alt="image" src="https://github.com/user-attachments/assets/b16225c0-1d6a-456d-a33f-7da33da73548" />
<img width="1090" height="858" alt="image" src="https://github.com/user-attachments/assets/e2e05b01-66ec-4b98-8eaa-6b3baf6b04c2" />

## HU19: Visualización de acciones sugeridas por IA
1. Debe diferenciar entre felicitaciones y compromisos.
2. Debe mostrar la fecha y resultado que generó cada sugerencia.
<img width="1118" height="225" alt="image" src="https://github.com/user-attachments/assets/d4e676b8-def9-4987-8043-a0a2065c2185" />

## HU20: Monitoreo de cumplimiento de diligenciamiento por líder
1. Debe mostrar el número de evaluaciones realizadas y pendientes por líder.
2. Debe calcular el porcentaje de cumplimiento automáticamente.
3. Si un líder tiene bajo cumplimiento, debe generar una alerta visual.
<img width="1078" height="387" alt="image" src="https://github.com/user-attachments/assets/674873cc-6993-47f8-a26f-d8c14f23ba41" />


# Pruebas Automaticas de Software

# Pruebas de Usabilidad