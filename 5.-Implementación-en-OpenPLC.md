En cuanto a la implementación en OpenPLC, inicialmente se asignaron las variables anteriormente definidas y se implementó el diagrama propuesto, tal como se pueden ver en las siguientes 2 imágenes:

![image](https://github.com/SebastianGuevara/PARCIAL2-PROCESOETIQUETAMIENTO/assets/78441763/511142fa-fd03-4a62-ba85-e8deffdca38e)
![image](https://github.com/SebastianGuevara/PARCIAL2-PROCESOETIQUETAMIENTO/assets/78441763/b4e66686-fcf4-4981-9fe6-362f7ac4a9ec)

Cabe aclarar que para el caso del INPUT0 el valor inicial se ingreso como true, por lo anteriormente explicado, como se ve en la siguiente imagen:

![image](https://github.com/SebastianGuevara/PARCIAL2-PROCESOETIQUETAMIENTO/assets/78441763/e7dad059-212c-421d-ac2a-62827f0d18f2)

Se comprobó mediante la simulación del software que todo funcionará correctamente como se muestra a continuación:

![image](https://github.com/SebastianGuevara/PARCIAL2-PROCESOETIQUETAMIENTO/assets/78441763/622ee3d7-cc43-498c-a24d-a3524f58f978)

Para posteriormente asignar la ubicación de los pines como se muestra en la siguiente tabla:
| Variable    | Ubicación | Pin en arduino |
|-------------|-----------|----------------|
| START       | %IX0.0    | 2              |
| STOP        | %IX0.1    | 3              |
| INPUT0      | %IX0.2    | 4              |
| OUTPUT0     | %QX0.0    | 7              |
| OUTPUT1     | %QX0.1    | 8              |
| STOP_LIGHT  | %QX0.2    | 12             |
| START_LIGHT | %QX0.3    | 13             |

Una vez asignadas las ubicaciones de los pines, finalmente se procedió a transferir el código Ladder al PLC/Arduino, como se muestra en la siguiente imagen: 

![image](https://github.com/SebastianGuevara/PARCIAL2-PROCESOETIQUETAMIENTO/assets/78441763/40ad3cda-95ee-465d-adb3-1a5b27c4d32e)
