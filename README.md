[Video de la demostración en YouTube](https://youtu.be/biWGbKaeTKw)

# Examen final — Seguridad de Redes

**Copia privada de trabajo — incluye el anexo de evidencias originales.**

**Emmanuel Orlando Rodríguez Núñez · Matrícula 20250798 · 9 de diciembre de 2026**

## 1. Propósito y alcance

Evaluar la exposición de Windows 10 a la suplantación de resolución local de nombres, analizar las evidencias de autenticación y comprobar las medidas de mitigación. El escenario utiliza cuatro dispositivos de laboratorio en GNS3 y VMware. Las pruebas se realizaron con la cuenta de prueba `Prueba`. El cuerpo técnico conserva las figuras seleccionadas; el anexo privado reúne las 50 capturas originales aportadas durante la práctica. Esta edición no está destinada a publicación pública.

## 2. Topología y direccionamiento

![Topología operativa con nombre y matrícula](diagramas/topologia.webp)

Red: `10.7.98.0/24`, derivada de los últimos cuatro dígitos de la matrícula (0798).

| Equipo | Interfaz | Dirección IPv4 | Puerta de enlace |
|---|---|---|---|
| R1-20250798 | GigabitEthernet1/0 | 10.7.98.1/24 | — |
| SW1-20250798 | VLAN 1 | 10.7.98.2/24 | 10.7.98.1 |
| Windows 10 | Ethernet0 2 | 10.7.98.10/24 | 10.7.98.1 |
| Kali Linux | eth0 | 10.7.98.20/24 | 10.7.98.1 |

El router se conecta a Gi0/0 del switch; Kali a Gi0/1 y Windows a Gi0/2. Los tres puertos pertenecen a VLAN 1. No existe ruta predeterminada en el router. La prueba hacia la dirección DNS externa de VMware obtuvo 100 % de pérdida y mensajes de destino inalcanzable. Una captura posterior mostró tráfico ajeno a la subred, por lo que no se puede certificar el aislamiento completo de capa 2 únicamente con esas comprobaciones.

Configuraciones: [Router](config/R1-running-config.txt) · [Switch](config/SW1-running-config.txt) · [Hosts de Windows](config/Windows-hosts.txt) · [Mitigaciones](config/Windows-mitigaciones.txt).

## 3. Estado inicial y conectividad

El router y el switch respondieron a las pruebas de conectividad mutua. Windows y Kali alcanzaron ambos equipos de red y se comprobó la comunicación Windows–Kali.

![Interfaces del router](imagenes/01-antes/01-router-interfaces.webp)

![VLAN y dirección del switch](imagenes/01-antes/03-switch-vlan.webp)

![Conectividad Windows–Kali](imagenes/01-antes/10-ping-windows-kali.webp)

La auditoría encontró que LLMNR no estaba deshabilitado por política, NetBIOS estaba habilitado (opción 0, predeterminada) y la firma SMB no era obligatoria en cliente ni servidor.

![Auditoría inicial de Windows](imagenes/01-antes/11-auditoria-windows.png)

## 4. Demostración y análisis de evidencias

Wireshark (4.6.9) registró consultas LLMNR procedentes de Windows hacia el grupo multicast 224.0.0.252, UDP 5355. Las consultas A y AAAA demuestran la búsqueda de direcciones IPv4 e IPv6. LLMNR y NBT-NS no autentican criptográficamente las respuestas de resolución. Una respuesta suplantada puede llevar a que el cliente se comunique con un destino no legítimo.

![Consultas LLMNR](imagenes/02-ataque/17-consultas-llmnr.webp)

En los registros de la demostración se observaron respuestas suplantadas de LLMNR y mDNS. Wireshark también registró una respuesta NBNS (UDP 137) desde Kali hacia Windows; no se determinó que esa respuesta concreta causara el intercambio de autenticación.

![Respuesta NBNS, recorte de la fila del laboratorio](imagenes/02-ataque/20-respuesta-nbns.png)

La evidencia de Responder mostró registros de autenticación NTLMv2. Wireshark registró negociación SMB, desafío NTLM y un mensaje de autenticación; la sesión terminó con acceso denegado. NetNTLMv2 es material de desafío-respuesta, no el hash NT almacenado ni una contraseña en texto plano. El resultado adicional de evaluación de contraseña reportó tres registros recuperados de una misma cuenta de prueba. No se demostró acceso exitoso a un recurso SMB.

![Evidencia censurada de autenticación](imagenes/02-ataque/21-autenticacion-censurada.png)

![Negociación SMB y respuestas de resolución](imagenes/02-ataque/19-wireshark-smb.webp)

![Tipo de mensaje NTLM observado, recorte](imagenes/02-ataque/22-ntlm-mensaje.png)

## 5. Mitigación

| Control | Antes | Configuración verificada |
|---|---|---|
| LLMNR | Sin política de deshabilitación; tráfico observado | EnableMulticast = 0 |
| NetBIOS sobre TCP/IP | Habilitado | TcpipNetbiosOptions = 2 |
| Firma SMB cliente | No obligatoria | RequireSecuritySignature = True |
| Firma SMB servidor | No obligatoria | RequireSecuritySignature = True |

- **LLMNR:** se deshabilitó la resolución local multicast de este protocolo para reducir el riesgo de respuestas suplantadas.
- **NBT-NS:** se deshabilitó NetBIOS sobre TCP/IP en el adaptador de Windows, eliminando su mecanismo heredado de resolución.
- **Firma SMB:** se exigió la firma en cliente y servidor para proteger la integridad de las comunicaciones y reducir el riesgo de retransmisión hacia servicios SMB que la requieren. No evita por sí sola toda exposición de material NTLM.

![Política LLMNR](imagenes/03-mitigacion/23-llmnr.webp)

![NetBIOS y firma SMB verificados](imagenes/03-mitigacion/25-netbios-smb-verificacion.webp)

Durante una comprobación intermedia persistió la resolución de un nombre con sufijo .local hacia la dirección IPv6 de Kali. Se propuso bloquear mDNS (UDP 5353) y limpiar la caché como medida complementaria. No se aportó una captura de la configuración final de esas reglas, por lo que no se afirma su aplicación como verificada.

## 6. Comprobación posterior y resolución legítima

En la sesión posterior mostrada, Responder no presentó nuevos registros de autenticación; Windows informó que el recurso de red no se encontró y que el nombre de prueba no pudo resolverse. Es evidencia favorable para esa prueba, no una garantía de ausencia universal de exposición.

![Sesión posterior sin registros nuevos visibles](imagenes/04-despues/27-responder-sin-nuevos-registros.webp)

![Resolución fallida tras la mitigación](imagenes/04-despues/28-resolucion-fallida.webp)

El router permitió definir registros locales con `ip host`, pero su imagen IOS no admitió `ip dns server`. Se utilizó el archivo `hosts` de Windows para resolución legítima estática, sin agregar equipos. No equivale a un servidor DNS funcional. Los pings a `router.lab.test` y `switch.lab.test` devolvieron sus direcciones correctas y 0 % de pérdida en los paquetes mostrados.

![Archivo hosts](imagenes/04-despues/29-hosts.png)

![Resolución legítima y conectividad posterior](imagenes/04-despues/30-resolucion-legitima.webp)

La captura final de Wireshark contenía tráfico DNS acumulado; no permite probar por sí sola la ausencia de consultas LLMNR/NBT-NS/mDNS en una ventana posterior delimitada.

## 7. Conclusión

Las configuraciones verificadas redujeron la superficie de ataque de Windows sin eliminar la resolución estática de nombres ni la conectividad con el router y el switch. La evidencia posterior respalda el resultado en la sesión observada. La validación completa depende de la demostración en vivo y del alcance de las capturas.

## 8. Archivos y referencias

- [Documentación técnica en PDF](documentacion/Documentacion_Tecnica.pdf).
- `config/`: configuración de los dos equipos de red, registros hosts y controles defensivos.
- `diagramas/`: topología real.
- `imagenes/`: evidencias del antes, demostración, mitigación y después. El cuerpo técnico contiene figuras seleccionadas; `imagenes/originales-privadas/` conserva las 50 capturas originales sin modificaciones. No se incluyen archivos PCAP.
- [MITRE ATT&CK — T1557.001](https://attack.mitre.org/techniques/T1557/001/).
- [Microsoft — ADMX DNS Client](https://learn.microsoft.com/en-us/windows/client-management/mdm/policy-csp-admx-dnsclient).
- [Microsoft — SetTcpipNetbios](https://learn.microsoft.com/en-us/windows/win32/cimwin32prov/settcpipnetbios-method-in-class-win32-networkadapterconfiguration).
- [Microsoft — SMB signing](https://learn.microsoft.com/en-us/windows-server/storage/file-server/smb-signing).


## 9. Anexo privado de evidencias originales

Las capturas se presentan por etapa. Las pruebas redundantes y los intentos fallidos se conservan como registro del desarrollo, sin atribuirles resultados que no demuestran. Los nombres originales de archivo permiten localizar cada evidencia.

<details>
<summary>A. Topología y equipos de red (9 capturas)</summary>

**E01. Topología inicial en GNS3.**

![E01 — Topología inicial en GNS3.](imagenes/originales-privadas/image.webp)

**E02. Interfaces y dirección del router.**

![E02 — Interfaces y dirección del router.](imagenes/originales-privadas/image%281%29.webp)

**E03. Consulta inicial de interfaces del switch.**

![E03 — Consulta inicial de interfaces del switch.](imagenes/originales-privadas/image%282%29.webp)

**E04. Topología identificada con nombre y matrícula.**

![E04 — Topología identificada con nombre y matrícula.](imagenes/originales-privadas/image%283%29.webp)

**E05. Tabla de rutas del router; sin ruta predeterminada.**

![E05 — Tabla de rutas del router; sin ruta predeterminada.](imagenes/originales-privadas/image%2820261209-122333%29.png)

**E06. Dirección de administración y VLAN del switch.**

![E06 — Dirección de administración y VLAN del switch.](imagenes/originales-privadas/image%284%29.webp)

**E07. Prueba de ping del switch a su propia dirección; no demuestra comunicación entre equipos.**

![E07 — Prueba de ping del switch a su propia dirección; no demuestra comunicación entre equipos.](imagenes/originales-privadas/image%2820261209-122600%29.png)

**E08. Ping del router hacia el switch.**

![E08 — Ping del router hacia el switch.](imagenes/originales-privadas/image%285%29.webp)

**E09. Ping del switch hacia el router.**

![E09 — Ping del switch hacia el router.](imagenes/originales-privadas/image%286%29.webp)

</details>

<details>
<summary>B. Equipos finales y preparación (11 capturas)</summary>

**E10. Configuración IPv4 de Windows.**

![E10 — Configuración IPv4 de Windows.](imagenes/originales-privadas/image%287%29.webp)

**E11. Dirección IP de Windows verificada.**

![E11 — Dirección IP de Windows verificada.](imagenes/originales-privadas/image%288%29.webp)

**E12. Conectividad de Windows con los equipos de red.**

![E12 — Conectividad de Windows con los equipos de red.](imagenes/originales-privadas/image%289%29.webp)

**E13. Interfaces y rutas de Kali.**

![E13 — Interfaces y rutas de Kali.](imagenes/originales-privadas/image%2810%29.webp)

**E14. Pings de Kali al router y switch.**

![E14 — Pings de Kali al router y switch.](imagenes/originales-privadas/image%2820261209-123421%29.webp)

**E15. Ping de Kali a su propia IP; evidencia auxiliar.**

![E15 — Ping de Kali a su propia IP; evidencia auxiliar.](imagenes/originales-privadas/image%2820261209-123433%29.webp)

**E16. Ping de Windows a su propia IP; evidencia auxiliar.**

![E16 — Ping de Windows a su propia IP; evidencia auxiliar.](imagenes/originales-privadas/image%2820261209-123701%29.webp)

**E17. Conectividad de Windows hacia Kali.**

![E17 — Conectividad de Windows hacia Kali.](imagenes/originales-privadas/image%2820261209-123851%29.webp)

**E18. Topología operativa de los cuatro dispositivos.**

![E18 — Topología operativa de los cuatro dispositivos.](imagenes/originales-privadas/image%2820261209-123931%29.webp)

**E19. Configuración de unidad virtual para VMware Tools.**

![E19 — Configuración de unidad virtual para VMware Tools.](imagenes/originales-privadas/image%2820261209-124526%29.webp)

**E20. Imagen ISO seleccionada en VMware.**

![E20 — Imagen ISO seleccionada en VMware.](imagenes/originales-privadas/image%2820261209-124605%29.webp)

</details>

<details>
<summary>C. Auditoría inicial y captura pasiva (7 capturas)</summary>

**E21. Auditoría inicial de LLMNR, NetBIOS y firma SMB.**

![E21 — Auditoría inicial de LLMNR, NetBIOS y firma SMB.](imagenes/originales-privadas/image%2820261209-124806%29.png)

**E22. Identificación de la cuenta local de prueba.**

![E22 — Identificación de la cuenta local de prueba.](imagenes/originales-privadas/image%2820261209-125014%29.png)

**E23. Captura inicial de tráfico DNS desde Kali.**

![E23 — Captura inicial de tráfico DNS desde Kali.](imagenes/originales-privadas/image%2820261209-125837%29.webp)

**E24. Información de versión de Wireshark.**

![E24 — Información de versión de Wireshark.](imagenes/originales-privadas/image%2820261209-125858%29.webp)

**E25. Rutas, DNS y estado de dispositivos de Kali.**

![E25 — Rutas, DNS y estado de dispositivos de Kali.](imagenes/originales-privadas/image%2820261209-130015%29.webp)

**E26. Consultas LLMNR observadas desde Windows.**

![E26 — Consultas LLMNR observadas desde Windows.](imagenes/originales-privadas/image%2820261209-130916%29.webp)

**E27. Resolución fallida de un nombre no registrado.**

![E27 — Resolución fallida de un nombre no registrado.](imagenes/originales-privadas/image%2820261209-130924%29.webp)

</details>

<details>
<summary>D. Evidencias de la demostración (11 capturas)</summary>

**E28. Vista ampliada de consultas LLMNR registradas.**

![E28 — Vista ampliada de consultas LLMNR registradas.](imagenes/originales-privadas/image%2820261209-131337%29.webp)

**E29. Registro de respuestas observadas en la demostración.**

![E29 — Registro de respuestas observadas en la demostración.](imagenes/originales-privadas/image%2820261209-131709%29.webp)

**E30. Vista adicional del registro de la demostración.**

![E30 — Vista adicional del registro de la demostración.](imagenes/originales-privadas/image%2820261209-131739%29.webp)

**E31. Evidencia original de autenticación de la cuenta de prueba.**

![E31 — Evidencia original de autenticación de la cuenta de prueba.](imagenes/originales-privadas/image%2820261209-132119%29.webp)

**E32. Tráfico de resolución y autenticación; acceso denegado observado.**

![E32 — Tráfico de resolución y autenticación; acceso denegado observado.](imagenes/originales-privadas/image%2820261209-132346%29.webp)

**E33. Vista original del análisis de un mensaje de autenticación.**

![E33 — Vista original del análisis de un mensaje de autenticación.](imagenes/originales-privadas/image%2820261209-132638%29.webp)

**E34. Vista complementaria de detalles de autenticación.**

![E34 — Vista complementaria de detalles de autenticación.](imagenes/originales-privadas/image%2820261209-132823%29.webp)

**E35. Resultado adicional de evaluación de la contraseña de prueba.**

![E35 — Resultado adicional de evaluación de la contraseña de prueba.](imagenes/originales-privadas/image%2820261209-133047%29.webp)

**E36. NetBIOS sobre TCP/IP habilitado antes de la mitigación.**

![E36 — NetBIOS sobre TCP/IP habilitado antes de la mitigación.](imagenes/originales-privadas/image%2820261209-133520%29.webp)

**E37. Tabla local NetBIOS; el segundo comando se ejecutó correctamente.**

![E37 — Tabla local NetBIOS; el segundo comando se ejecutó correctamente.](imagenes/originales-privadas/image%2820261209-133704%29.png)

**E38. Respuesta NBNS observada; también aparece tráfico ajeno a la subred.**

![E38 — Respuesta NBNS observada; también aparece tráfico ajeno a la subred.](imagenes/originales-privadas/image%2820261209-133744%29.webp)

</details>

<details>
<summary>E. Mitigaciones (4 capturas)</summary>

**E39. Política LLMNR configurada con EnableMulticast = 0.**

![E39 — Política LLMNR configurada con EnableMulticast = 0.](imagenes/originales-privadas/image%2820261209-135225%29.webp)

**E40. Aplicación exitosa de la configuración de NetBIOS.**

![E40 — Aplicación exitosa de la configuración de NetBIOS.](imagenes/originales-privadas/image%2820261209-135554%29.webp)

**E41. Verificación de NetBIOS y firma SMB obligatoria.**

![E41 — Verificación de NetBIOS y firma SMB obligatoria.](imagenes/originales-privadas/image%2820261209-135842%29.webp)

**E42. Resolución residual por IPv6; riesgo asociado a mDNS o caché.**

![E42 — Resolución residual por IPv6; riesgo asociado a mDNS o caché.](imagenes/originales-privadas/image%2820261209-140224%29.webp)

</details>

<details>
<summary>F. Comprobación posterior (8 capturas)</summary>

**E43. Sesión posterior sin registros nuevos visibles.**

![E43 — Sesión posterior sin registros nuevos visibles.](imagenes/originales-privadas/image%2820261209-141249%29.webp)

**E44. Windows no encuentra el recurso ni el nombre de prueba.**

![E44 — Windows no encuentra el recurso ni el nombre de prueba.](imagenes/originales-privadas/image%2820261209-141259%29.webp)

**E45. Registros estáticos del router.**

![E45 — Registros estáticos del router.](imagenes/originales-privadas/image%2820261209-141812%29.webp)

**E46. Consultas DNS sin respuesta; el servicio no quedó operativo.**

![E46 — Consultas DNS sin respuesta; el servicio no quedó operativo.](imagenes/originales-privadas/image%2820261209-142126%29.webp)

**E47. Resolución legítima mediante hosts y pings exitosos.**

![E47 — Resolución legítima mediante hosts y pings exitosos.](imagenes/originales-privadas/image%2820261209-142421%29.webp)

**E48. Archivo hosts con los dos nombres legítimos.**

![E48 — Archivo hosts con los dos nombres legítimos.](imagenes/originales-privadas/image%2820261209-142524%29.png)

**E49. Vista acumulada de Wireshark; no delimita por sí sola la prueba posterior.**

![E49 — Vista acumulada de Wireshark; no delimita por sí sola la prueba posterior.](imagenes/originales-privadas/image%2820261209-142544%29.webp)

**E50. Vista adicional de tráfico DNS acumulado.**

![E50 — Vista adicional de tráfico DNS acumulado.](imagenes/originales-privadas/image%2820261209-142908%29.webp)

</details>

El informe PDF incorpora este mismo anexo completo. Las configuraciones de red suministradas permanecen sin cambios.
