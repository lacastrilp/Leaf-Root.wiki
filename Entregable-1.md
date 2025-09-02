## Logo 
<img width="300" height="300" alt="Logo Leaf & Root" src="https://github.com/user-attachments/assets/115b5d4a-c6a6-4930-94ce-dcffeec9c050" />

## Modelo Verbal

**LEAF & ROOT** es una tienda online especializada en productos de origen vegetal, con un enfoque en opciones veganas y vegetarianas. La plataforma busca fomentar un estilo de vida saludable, ético y sostenible, ofreciendo a los usuarios la posibilidad de identificar de forma clara si cada producto es vegano o vegetariano, y brindando información transparente sobre sus beneficios nutricionales y ambientales.

El proyecto consiste en diseñar, desarrollar y lanzar una plataforma digital de comercio electrónico, que permita a los consumidores acceder fácilmente a productos de origen vegetal, conocer sus características y comprar de manera segura.

**Alcance del Proyecto:**

1. **Desarrollo de la plataforma online:**
> - Catálogo de productos clasificados como veganos o vegetarianos.
> - Sistema de filtros por tipo de producto y beneficios nutricionales.
> - Carrito de compras y gestión de pedidos.

2. **Gestión administrativa:**
> - Panel para los administradores que permita la gestión de productos, inventario, precios, promociones y pedidos.


3. **Comunicación y educación:**
> - Sección de blog con contenido educativo sobre nutrición vegetal, recetas, sostenibilidad y bienestar.
> - Etiquetado informativo en cada producto (ejemplo: libre de crueldad, sin gluten, orgánico, etc.).

**Actores Involucrados:**

1. **Clientes/Usuarios finales:**
> - Personas interesadas en productos veganos o vegetarianos, así como quienes buscan alternativas más saludables y sostenibles.

2. **Administradores de la plataforma:**
> - Encargados de gestionar inventario, productos, pedidos y usuarios.

3. **Proveedores de productos:**
> - Empresas o productores que suministran los artículos de origen vegetal.

4. **Equipo de desarrollo y diseño web:**
> - Responsables de la creación y mantenimiento de la tienda online.

5. **Aliados logísticos:**
> - Empresas de envíos y transporte que aseguran la entrega de los productos.

**Beneficios de la Propuesta:**

1. **Para los clientes:**

> - Acceso sencillo a productos veganos y vegetarianos certificados.
> - Compra segura y confiable con entregas rápidas.
> - Ahorro de tiempo al centralizar múltiples productos en un solo sitio.
> - Contribución a un estilo de vida más saludable y respetuoso con el medio ambiente.

2. **Para la sociedad y el medio ambiente:**
> - Promoción de una alimentación ética y sostenible.
> - Reducción de la huella ecológica mediante el fomento de alternativas vegetales.
> - Creación de conciencia sobre consumo responsable.

3. **Para la empresa:**
> - Posicionamiento en un nicho de mercado en crecimiento.
> - Fidelización de una comunidad consciente y comprometida.
> - Oportunidad de expansión hacia otros mercados nacionales e internacionales.

## Diagrama de clases

<img width="300" height="350" alt="Diagrama de clases Leaf & Root" src="https://github.com/user-attachments/assets/1d1400f3-33f0-455b-9cdb-190a5482dcb1"/>

## Diagrama de Arquitectura

<img width="400" height="250" alt="Diagrama de arquitectura Leaf & Root" src="https://github.com/user-attachments/assets/405f2ad1-8e83-4deb-af04-40efe3a3ccb7" />

## Guía de Estilo y Reglas de Programación – Leaf & Root  

1. Guía de Estilo de Codificación  

### Nombres de variables y funciones  
- **Variables y funciones** → `snake_case`  
- **Clases** → `CamelCase`  
- **Constantes** → `MAYUSCULAS_CON_GUIONES_BAJOS`  
- Usa nombres descriptivos y claros; evita abreviaciones innecesarias.  

### Importaciones  
Orden obligatorio:  
1. **Módulos estándar** (`os`, `datetime`, etc.)  
2. **Módulos de terceros** (`django`, `requests`, etc.)  
3. **Módulos locales** (archivos propios del proyecto)  


2. Reglas de Programación  

### Modelos (`models.py`)  
- Nombres en **singular** (ej: `Product`, no `Products`).  
- Implementar `__str__()` para facilitar debugging y uso en admin.  
- Usar `Meta` para `ordering`, `verbose_name` y `verbose_name_plural`.  
- Evitar lógica compleja en los modelos; mover a **services** o **utils**.  

### Vistas (`views.py`)  
- Las vistas deben ser **lo más delgadas posible**.  
- Toda la lógica de negocio va en **servicios** o **helpers**.  
- Usar **Class-Based Views** si hay lógica repetida o extensible.  
- Cada vista debe renderizar un template que extienda de `base.html`.  
- Usar `@login_required` o `@permission_required` en vistas restringidas.  

### Rutas (`urls.py`)  
- Toda ruta debe estar asociada a una **vista**.  
- Nombres de rutas en **snake_case** y descriptivos.  
- Organizar rutas por **aplicación** (modularidad).  

### Formularios (`forms.py`)  
- Usar **ModelForm** siempre que sea posible.  
- Validar datos con `clean_<field>()` o `clean()`.  
- Evitar validaciones duplicadas si ya existen en el modelo.  

### Templates (`templates/`)  
- Todos los templates deben ser **HTML**.  
- Toda vista debe extender de **`base.html`**.  
- Usar **bloques (`{% block %}`)** para permitir herencia limpia.  
- Mantener consistencia en nombres de archivos (`snake_case.html`).  

### Autenticación y Usuarios  
- Todo usuario puede **registrarse, iniciar y cerrar sesión**.  
- Los administradores pueden **crear, editar y eliminar productos**.  
- Los usuarios pueden ver su **perfil, historial de compras y datos personales**.  
- Al crear una **orden**, debe pedirse **dirección o lugar de entrega**.  

---

3. Git y Versionado  
- Commits deben ser **claros y descriptivos** (ej: `fix: corrige validación en formulario de compra`).  
- Cada desarrollador trabaja en su **propia rama**.  
- Pull Requests deben ser revisados antes de hacer merge a `main`.  
- Si un compañero hace un push que no siga estas reglas, se debe **remitir a esta documentación**.  
