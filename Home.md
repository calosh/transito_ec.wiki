# Importar Base de datos existente con Django
## Importar datos desde SQL
### Crear base de datos
1. sudo -i -u postgres
2.  psql
3.  create database base_transito with owner=postgres;
4.  \q
5.  exit

![Crear base de datos](https://lh3.googleusercontent.com/AXY4BDulS_NwR1RfL7AEDaQ6DiwxnTYn4eseFBQcPHLjLgnhplTn_LqXyZADgA3nH30XZ9AK6kbqbubfyVydut5jVX-wSgVyuXvOnK9cy1JXTvaJweQQNW8OHX13lfjbbxQAvC9154UQMED_u_POuB9BL-MGrRDx2aDcDPS4fTWW9jTbEhRKlPHNfUSL_E1-yaOeHie6AzRFM_bEbCg1aN3kNhp0V57IsH9lAm8zKobNi0bvBhOIZclkJpq-CZEGwFVbkVuyQ3CZ6aGys2Djjo-VhQWZ7QBPkb-DY8VRZ6lTXRW7lPo7ueQbwq8QHshwNXN0xk2jbEKc3aWeXGVXABSHFp2QpEGHaFd5A7zrNQAIj-WC6EzJJ4iO6ZojdFCfCyV8xb7fqbp11MHoVT5_W79P5-qBsaoMw3hFu5WpO5VNKapA8u-pqgc3Bt-Nez-ORhQqtQHt1-DHvMyDpFZRiG6S3YYFYdHGzikt8AL8MrVm9kspKRHEbboB1A-3h1EExD0HlnQp_hdPcnjpuuyyIMwh_WeUYOLsbRjgHDvW0qrlVW0Aze1Q6WkI1BphSFHRum1CkYumzZOLuk5i3y77BV1KmBm0zeHY93-rBviZ6GOmCs5V=w519-h183-no)


### Descargar SQL e ingresar al directorio en donde se encuentra

*cd Descargas*
### Crear tablas e importar datos

*psql -U postgres -W -h localhost base_transito < base-respaldo.sql*

![Crear tablas e importar datos 1](https://lh3.googleusercontent.com/hdENhegKdfJV3uZF6fLiRllae7sqBkUuVB_SzsdhIV-Du-CrJ1lbjTrgllVUKvcbCaacOF1o1xxLevoz__SCV0xEKqLDEzzVm052i3XsKE2E_7tFTOinHtLp0ljRPsvCgaAJws18CHquy8ldFRTODi10Vbixc2I4aB03LVOVlp5o3_YU69VIWqIpE-lZ1Q1SDMcYEXN-TOw2QzcH-nsEwTO4Oqh-tA6-T9f5LVNIpBjDczrhL5zsiSp0Kq-trLSLrJqSHknE0bETv5IYMqJKTMia07ON_gEg73f7QPD2_aJRLKP-XEzOUOkz1-ZjEA3NwohW7gK18y6RW7CbLBWJ-FNH3dMXnxR9R8y3Zx4gasJSsUajzhtYtae1sWDyZngm8s9SGRiv4K-IjjeRMbensbP4htPB6Re7i7qc2Rjq2ju38IyFskdkkSfn_KLgwkUX0ca3qKoAui1XDF4HTMh_l6VRrLhfSnHa0Y-j6xEtBRK_OMAVDGc0Igg6NLvkFsOl5DCBB9AG-hwLp79qiQ7lVwLSlmkeVu_TFtTGmgN8y5QlF2Hi9jjRO8hbRUV03Vl8ZQApbX6o3vipaTqZobQsiC3tCUVxqzC12muAaPCTVndiO_1U=w765-h669-no)

![Crear tablas e importar datos 2](https://lh3.googleusercontent.com/AU3dCuks8zXO5v_BLwSYhDM2t-wb0g-dqapsEfyQDGR0YEsyJv4skqJcHl0aiFalYTkiP-fhdtxZUqpbHs9-zSGrtlzJS2Oxx3MVqcH8begmKVNRPI7fwa4LdKQ7wTWa74swKIFwOwCFdQ8Q7wVLQyVAFdY-4XI7eqApSixfdKdC0ZJWnD3tgBpL9YF1EyIiH-XXHDbkNQwknwXk-VHGf8LLaP9BDHeN0qhrRNqgrjMRIsNWH6moQexJjcHVySbTvIQ3UgyQKvotUXDH79gc5_uClxLCedTC8R_iCJKfNdn2VRsbEKCAd_79DZ_dkeTRYDAvxZ_p0T0QCjkDVnOchpGbXWJf2X8Oaj2-nzTFN877ATRvbVTJcpEPeGtHsoi-C19hZoY2iNtIGuw7ZFxmF8uY03xzERTojl41M4yDjY5Z57t30A3mwmOaf836bmIfqIcoltfpf2s_UOEf6qB_eouS2kL1FupO893o2AHbFqoF5FdKw5OYDCRLmg-REt0hm6h8zK8xalrwCL4y1BK2v3IoKfdinVEeu_GTrr4_cClbWw0Q3L70KSWUDiSr4Dbk8WSMBi7h6j3vvlsEpEppiSnvMjsCtkRCG6tcPxTqb9PPjBQK=w429-h664-no)

### Ingresar a la base de datos

*psql -h localhost -U postgres base_transito*

*\d --> Mostrar tablas*

![GitHub Logo](https://lh3.googleusercontent.com/FG-k8lMkkxQq2fQZjA5HajO0AiRAlYkZQtAX4eEi6Ljo0peUGNsnGWsnd1nsfUY_UnHavM0ENG3vq8urdHIUq3cFdTe6ofdGvvDsSHzwoRi4ZkqLhGMfgGNXRhh333VXW67ahmV8314ADjs0aBMWP0TzlAqicGMdSvfrzg46hemNNrgzgCClzVf0FYVHHIyLmS4c3tmbhsuZ9gO-VrMAqCd529Vfb3qDA-It5RWJXkCq48xIz9ewhOLykhDpquePFs5hQffvyEdEzK2kKW2NgdFizrxMZCvMpmZCjogmdbhQqRAuLI3aegsGOrnOz4TE4rwrSmncVWR-lGFGR5mvcHkY7Lde9dkYGdXqXEHrKgMxizcCYZRULWG_L_wiB2ZIGwhL_U_wyLVSnZQdWH9cPd8EoCvljd_D9SssDAjnsl4q1N75oNnKGr5dyeCmPVX9pVsnpAGz1i6RgObghBmyKPojTlqXUHJ33yNEuubddPHGlABHuqa1E4Lk5Qk6EcH16PlaYP5TT2Kn-HUp-HiCtob5ig-522FsKNcdW90f85AHb-gwEm9_de-EMHtLMJg_wLWxFZbRBbNhA9e6QLdoaaW18zNdlrxkKkLfv0X-_2_pZ0Ts=w828-h368-no)

*select * from vehiculo;*
![GitHub Logo](https://lh3.googleusercontent.com/VNb5N4ybU7XddGLnSri2d1mwxTU_nZfH7alu556y_aIKtVNp2QYDwTVU6QAv3jz8VeIqpOxGUl_6DXC6bDIgIBGjZcL8A7PO2NHpcpQ2uOBxRxnosoOM3P8uzYn_3Cf2o2h5HreWRr57wPWiSJQttpz_Xo2AhLp8fflqgAyKDw8a6WUSrEo1VNrzg6hHBjSVGrdBEo-69zu5XkxnOqmYwfb_Kn_d2iC8AQixVAflNMKwY2XLLEkzDRcM8gm3Uo5dsItrpJUtpn5zqaghmkVnUf1RL5Nq-GVbN7x4X9aCEEFaYQdV5DZw_6Wuuwm3400dnqYM9zLMvGuZ1FeLeWPAXexACCK8e8ShvC7bsT4d9LBohJXBxb4JN7L3ydU_EcG6UGYsPnnILXvAKKzWucmu_KANhQEeUXmFwl7CpnwtH4wO3-aUfhZ8XRmS8bu4-WncBZYO7mX-MR7RMV3XoCrVAmlkfzAevbrgrlK5uCR-Pn-zQl0XUxJe-ccDcNywZvAdrSbPTtejVAF5Ec4jp4KVtXE2e11VXxOfEhqmqR3EUqADzdmG0RSdjVvGYsoA8REZLOuEh5XzoOPy9Ppphuv1GFsegJb17Ry4P-nKgrXDQ-5_9d_a=w1068-h271-no)

## Crear clases a partir de la base de datos existente

### Crear un proyecto

- mkdir proyecto
- cd proyecto

### Crear un virtualizador
*virtualenv env*
### Activar el virtualizador
*source env/bin/activate*

### Activar el virtualizador
- pip install psycopg2
- pip install django==1.8

### Iniciar un proyecto en Django
*django-admin.py startproject transito_ec*

![GitHub Logo](https://lh3.googleusercontent.com/C9teN5_SJur_KDzdwqhpTFM79SfSYxIZOEImSR5GenQq-M51wbNr5rpWIvY6rsUp89bg-tBv7yXLcWDutSbhBOa7CyCFE4ajaCghHopYN7pNpLKk_lHe-B-ekSpBRw0uMYeo82bf5X95DltYONUrhXtdSfbDXDUt4AyNVgB6KPF31zU7bvAxnjBna-MD9QxuP7fNaNdc7PQpUZleeGvuSNIRXSHPL_RxR9dwZiu_C73y5PSKXsAZzdy6C7NL3WgSx0Ik_TzbQCYmegYzd6Nyh3MUqX-GBI2uxsvaA0yV2p1LhG7mDdN1tj1uWkwHB-V2-YJe08S_GLsNzbteawf8U9FBu65m1xL-aYMIRPl2_1iHibZVeAftjcC1auiUPaf-bxXR0E8IlmPF76IoIQT128uF8t-bna3rPCOEC8RClrf8gBegr7J9KyE2UqnIOtjO_mfZ7E6CvIWuIjEsxe7zFTqmmkZy2f5JBXeOBriRruhXcEJIjQmr0LpPt-DU2p0LYRshvrTGB6hG2yMlonwDBMuxTknQmrfZ9TC7D6PjzHKH1mIMcgf1RSjNh9RPtxeOTFw1mZXh2MwEgNtgkVQmi2wjkbLYeOFx6hCFjQQ-yDo7Do_1=w607-h276-no)

![GitHub Logo](https://lh3.googleusercontent.com/GJpMKxKdp9H3J9WK0B8Jj2Vuy4h_h-jb6nCV2KkvRKYZMV5Qw-qOayPYXUORGlVWD5j7JvF0pAsnxTRqI5GroZ2Sc1m9w5iWVvShJk7wK2UWwZYcAkWLGfccqzuC5zTtRUukuaLeG8HeLNw2kqxQmuQxKS6uKbGkrnNKb3QiJLaZ8qC_TtDBa1MIIgxU9aeIIs4bv0W61QoTMltjHPg_r-Vxib-qcfrntMdN3pFHuyPKosjd4r30a-tSK8ONmjzRXYPRvdHy8ze7V0KFcX7LeuH8qudmAk2KuwUiqWIuQ8vLIkgbUhHMmy--jbZBU5AKSA3l-3rxs3w4sJuicQPBqNgz9_fIU8vYqCbF08ffC-jNrKL3FwHNND60zBuCiSlUtTQ3ItsOqVLKclhRJeK9PFPsPnUuP0cwMlRhpuiW4B08VkZYIAn4sdBDJBPVCj8UR8K5FGUGX5aOap8j2aQkR0nOulRjbHiMPA5QO52629lgYOA3tFysi5f4CL7qOUcnrSjbDcGlOIlkxFo_PPNDlO3JpeH8BfyAhxMgYA1M29r-e_jMvvM1HxgdFXzbKPtLBaOTkgpfBXtKDzrN48PIUdlqQZrwJQvMlY7e9xhKR9CXaDJz=w412-h229-no)

### Configurar base de datos en el archivo settings.py
```python
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.postgresql_psycopg2',
        'NAME': 'base_transito',
        'USER':'postgres',
        'PASSWORD':'utpl',
        'HOST':'127.0.0.1',
        'PORT':'5432',
    }
}
```
### Inspeccionar base de datos y exportar resultados.
Para hacer el uso de una base de datos existente se utiliza el comando inspectdb el cual nos permite crear el modelado, el cual podemos utilizar para interactuar con la base de datos.

*python manage.py inspectdb > mimodelo.py*

Clases creadas a partir de la base de datos existentes, mediante el inspectdb:

```python
# This is an auto-generated Django model module.
# You'll have to do the following manually to clean this up:
#   * Rearrange models' order
#   * Make sure each model has one field with primary_key=True
#   * Remove `managed = False` lines if you wish to allow Django to create, modify, and delete the table
# Feel free to rename the models, but don't rename db_table values or field names.
#
# Also note: You'll have to insert the output of 'django-admin sqlcustom [app_label]'
# into your database.
from __future__ import unicode_literals

from django.db import models


class Clasevehiculo(models.Model):
    descripcion = models.CharField(max_length=60, blank=True, null=True)
    idclasev = models.AutoField(primary_key=True)

    class Meta:
        managed = False
        db_table = 'clasevehiculo'


class Combustibles(models.Model):
    nombrecomb = models.CharField(max_length=60, blank=True, null=True)
    idcomb = models.AutoField(primary_key=True)

    class Meta:
        managed = False
        db_table = 'combustibles'


class Provincias(models.Model):
    nombreprov = models.CharField(max_length=60, blank=True, null=True)
    idprov = models.AutoField(primary_key=True)

    class Meta:
        managed = False
        db_table = 'provincias'


class Tipovehiculo(models.Model):
    nombretipov = models.CharField(max_length=60, blank=True, null=True)
    idtipov = models.AutoField(primary_key=True)

    class Meta:
        managed = False
        db_table = 'tipovehiculo'


class Vehiculos(models.Model):
    placa = models.CharField(max_length=15, blank=True, null=True)
    modelo = models.CharField(max_length=6, blank=True, null=True)
    marca = models.CharField(max_length=30, blank=True, null=True)
    tonelaje = models.DecimalField(max_digits=4, decimal_places=0, blank=True, null=True)
    asientos = models.DecimalField(max_digits=4, decimal_places=0, blank=True, null=True)
    idtipov = models.ForeignKey(Tipovehiculo, db_column='idtipov', blank=True, null=True)
    idclasev = models.ForeignKey(Clasevehiculo, db_column='idclasev', blank=True, null=True)
    idcomb = models.ForeignKey(Combustibles, db_column='idcomb', blank=True, null=True)
    idprov = models.ForeignKey(Provincias, db_column='idprov', blank=True, null=True)
    idvehiculo = models.AutoField(primary_key=True)

    class Meta:
        managed = False
        db_table = 'vehiculos'
```

### Crear app autos

*python manage.py startapp autos*

*Agregar salida mimodelo.py al models.py de la aplicación*

![App Autos](https://lh3.googleusercontent.com/vqN0WzF4OYnEUTVGg66q7pJUzUAhGI9ZpzzlFzMP7nnn7Z--q4V-mHE7B6SK2O9YXmKHHpAsSuJrGfnCohncTjXjEaMLeqw0sVAdVMX1LldFPGrlrPieI-Z-UsFiSrwgoyUTG01mJqaAnF8Xt1-jaC0ADVIm1V0e0-P7ZT1mjSo5lcNh2PSJOmnu3sUqow2g6d4nVHUBt5pPUqSv9adwlPnJsN06EuRCB7SSuY0AGWMcvNTrD0MkuWxV8akCEZq6aBrlxMnRFKBAs9je54Fq5JYvmUznr16VZcxjoSb7j3iD_rfUC7qibA_BHMdcTFJ-RtPww68ucSk54Pnd-zIp7PgnefMI4Mm9pvfuUpbMZawIHdwtNbn9_Cs-uDkNR8mpy4xcnmMbWZlMyDhN-QgIvHwRSoF5z7D5qjfQJdN34e0A0ZMNV6pXtCBX1uGSXvl2uW-qhOqR0rQ5BQNii2x0HwgUmQMFn1PcAYQiefCVzNe5gaHhuc5Io_NJ62iK_VI5OyUaxLbcKGB6UqDU7sFSs0RBxiglnAWHaKVmbb9h-4KEJR0aT8MlszoPinhiCjgITtOxH4M0OBSC3WinNup_ZNuguDoeOqxozH0jbhMYu-syhTxW=w681-h53-no)

### Agregar la app 'autos' en la variable INSTALLED_APPS del settings.py
```python
INSTALLED_APPS = (
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
    'autos',
)
```
### Crear migraciones para los modelos de la aplicación autos
*python manage.py makemigrations autos*

### Aplicar los cambios detectados con makemigrations
*python manage.py migrate*

![GitHub Logo](https://lh3.googleusercontent.com/KLPFopqpUJLGo3H_iLlac_c2pAIPvmj9HAoHJLiATh70lJ3XbNu-fjEsX3dwBW9Slq9I6gOZshrU8z9OeC2HyZD4rPXzDM-Qp_QEgCmO87KxgvHq9hszint_Lxg7_FStAGrqn90v2Zp-ZUWqFQqWRaXscyyEyrx_Mi8T7tmfty-XIhePcVtBefA1NOuA8KtI1G70t7UPEh9U2NTXgInA_TFoPAIU8ARE_vrpGS_jtrw1tTQBT4xO8FXxYXhFFlt8KWYQK40N24G6lMNauKnvT7pjrBF2NxDQNL8ym5F682MKrWksA2oU34nGjqt1l22V7AHE6xF5meMk1sS0sEPilLXGRY64OfXxBMKLu6yd53K4TGQ78Jgk32FAsaRbf5S0Z7ITvYHzSOOXfT90udu8X3ODYHMWKsQlNfSUzgc48R7mWGYp2leADvAhff8NeDfyf1YrV8YjkQT7ES0l7CfBwBKW4adLokVOmSG9u5juujU21-1HHzdeTTTlxVCblhb9Lr8RO_4tYnqBwez9W0V5Oj8XS6D_qnyELCl2G9fvSwQs9BTBFc8JbM6IOXGuQfFBXN_nizqfLVf_Db8-jVA9TRM-7HyWJUtF5j8YbpSvleAvdS4h=w667-h454-no)

### Crear superusuario
*python manage.py createsuperuser*

![GitHub Logo](https://lh3.googleusercontent.com/TYWh4IM2c1JbZCEn9cKg01LEZwMFoaoGh4x-9DiQ5HIMuTUIn11kxrGEdZAGR5J2bEkli4Tosw266iLeuTFXvTNIzJos46QAl52UwPVnZMcujX1YtCTqhWMLaBpcNde3B2J04QMmybwPo6OcSxSypXS9K0MQbFNlUsrO1A11N0_BntPufgPbWFtI2MVZGCWUQjf8UB6W5z4bRfsarLpGkKNhIfW_3-p9OzQo778jFAujZ8ngyqg-lzdHahFnPNQ3o8bI_c3WrIGzKIfDHAc5ueH5954n--hcH6MGSn8KilYb88lGsbBnlkYW4nZLVJh8omd30tbkTFiDcGjsml9iWoY22ugejoP3_vu232harCVXVHMeJQJNpcMGCHWoPhD9fP2JINrUeUxl23V4x0fVEwKgGobIdfikLTOxZhgQ2Exrz-6Lct8bdgQbiFDfqihvG5mP8HLUDJy_W_a-BMt6aREaVQeeMiPni112wDgYB-_kFuAyGlgTZADnS1vra9wtODglVtUQ2tbTjF1ne5tdjvjOkd_4O0bFck3VflQ-OgInQP1O-p8mqiY0lTX7jE-vu_yK6q2LxO9RfTpzaWe-YOMeQ_Y7CbM4jY72Rig1r1Kg--3M=w621-h102-no)

### Agregar las clases al admin.py

```python
from django.contrib import admin

# Register your models here.

from autos.models import *

admin.site.register(Clasevehiculo)
admin.site.register(Combustibles)
admin.site.register(Provincias)
admin.site.register(Tipovehiculo)
admin.site.register(Vehiculos)
```

### Ejecutar servidor

![Ejecutar servidor](https://lh3.googleusercontent.com/pbFYNKFksCMea4vHPVuU59OuetT1VOyflt9N-mTSjw1Edtdnqdd0q0BCpBNeJZKjNXJcHkfjiZkYh5PjX7tWwOI7Ja-y_7OwX7QNTj9qGrA4oxi2noCpdUGLcQ39fY9Cy7OPjDYL8Uwsezt_A4pc26lKmLIY-GT8mLdVWrijM5DkQdj6bxIl4TDDo-s8436osV3N9G2VXEk9oXZcjDe2K4Ddg89r84CooDErJ5IwyliUzyb1kIqHo8zMljF8YzZUmTqJk_xdHSuTjqJF4utqTQ6jMYZZP3WElf2_7wWVpgk7zgECvj76Y7Faw9eFVQVcQLJgRUc_t8SgRLgEGGwGS3HqBsN7vUuQxe68WwCmf5S55joMPmrMk1gnajLWRXDiBRrpnJK0AqQkAO5BsZ3WXaoquiU_DggJ2hoz51H90vcIXL7Cb4GzY6DYw47-7MmUhktXLrGbMaNoB-KZ5lCMyw9APnm15Ydgm05Ws9BdZITh8Vwpezk_r1Z5FVJCAd8icHfWvw0YSplceKQTk8xUl2R1wyBHbXVT3A3fCgy4vGcqfcz4SmPyruZmqNxIE8O8KESuhO0rt6L6nuHJx9s4AnRW_q6U6MbQMKck0FMoStPPOf0x=w610-h130-no)

### Admin

![Admin](https://lh3.googleusercontent.com/KYyLBfr9DsUHV-kxn0vVd-T8pLTb8nZzGvY5_5Jdy6n7IelpH9uN4OJ6pb19pDzW5zShwUmV0ad0VEdaz1kFB6je0MHT0Oilj_0k7OJSBdBWrn6D1mz4cNmxn6yATVShNsblsotaERaOUBWcU-lnSspNlRp92O41Faa5a3thXWXNxG7EM9SOrMsHQ0azYKHGDg-Y4Xru3a-RSPvYe8ulbtALA9XbgKDnRGbPzsj0jqUHeNV4_MVyr7Y4HvG2yoqMT4-xlIY0Z-nnOBHhjg3ZQSwspBmmPXZ96kQ4Xuw5adj_2Mh0NY5nMNpy43DX_42D2eCKNoGoreeTQk6iTUwjR6J5ScYTEM6Ugb8J1DdubIW34btOxSmmFS6M6Gkcf4qif1zoGRXRhCpXBaAhptpY9z2uwuU1FEvCSG2W0ph4evV2H_LYIy4sEFufL60I6onfQsvQS_uICSal50ImobpX6t_AN6VNe6XLYgsbBr4-6yJ7PXDP45Vr2Zxz_bTVqcfcU3_XGkzRH7TLsnRxQAvYRZIDUvAseau2K6YMFgQJwEOqUxkc_EgOpFmeZAEbJf3Wo0H7nTEJO40xtMe-X2Wc0X92OdEYzyqWXzztoI3SiswRZPq1=w773-h375-no)