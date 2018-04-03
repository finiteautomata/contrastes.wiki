# Contrastes


## Notas sobre lo que hizo Dami

Orden de los scripts:

1. `users.py`: Recolecta los usuarios de cada provincia siguiendo los 
2. `corpus.py`: Por cada usuario, recolecta su timeline
3. `datosUsuarios.py`: 
4. `textos.py`
Por cada palabra y cada usuario calculo su ag of Words, y finalmente en `save_dicts` guardo los diccionarios a usar
De aquí salen
- `train/train_prov.dict`: CSV con tweets abreviados
- `train/train_prov_dict.json`: JSON de palabra -> cantidad
- `train/train_prov_users_dict.json`: palabra -> usuario -> cantidad 

Acá también se hace la normalización en `dictionary`

5. `contrastes.py`
De acá llamo `load_dicts` que carga los diccionarios generados en el paso anterior, los hace merge, y los "guarda" en las tablas

