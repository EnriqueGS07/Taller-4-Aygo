# Hello CDK - Proyecto de Despliegue con AWS CDK

Este proyecto contiene una aplicación AWS CDK escrita en Java que despliega una función Lambda con Function URL habilitada.

## Descripción del Proyecto

El proyecto incluye:

- **Stack CDK**: `HelloCdkStack` que crea una función Lambda con Node.js 20.x
- **Function URL**: Endpoint público sin autenticación para invocar la Lambda
- **Bootstrap Template Personalizado**: Plantilla CloudFormation modificada para el bootstrap de CDK

## Recursos Creados

- **AWS Lambda Function**: Función "HelloWorldFunction" con código inline
- **Lambda Function URL**: Endpoint HTTPS público para invocar la función
- **CloudFormation Output**: URL de la función Lambda

## Pasos de Despliegue

### Paso 1: Clonar y Navegar al Proyecto

```bash
cd hello-cdk
```

### Paso 2: Compilar el Proyecto

Compila el proyecto Java usando Maven:

```bash
mvn clean compile
```

### Paso 3: Bootstrap de CDK con Plantilla Personalizada

Este proyecto utiliza una plantilla de bootstrap personalizada (`bootstrap-template.yaml`) que tiene varios roles IAM comentados. Para hacer el bootstrap:

```bash
cdk bootstrap --template bootstrap-template.yaml
```

#### Recursos Creados por el Bootstrap

El bootstrap creará los siguientes recursos:

**Recursos Activos**:

- `StagingBucket`: Bucket S3 para almacenar assets de CDK
- `ContainerAssetsRepository`: Repositorio ECR para imágenes Docker
- `FileAssetsBucketEncryptionKey`: Clave KMS para encriptar el bucket
- `DeploymentActionRole`: Rol IAM para acciones de despliegue
- `CdkBootstrapPermissionsBoundaryPolicy`: Política de límite de permisos (opcional)
- `CdkBootstrapVersion`: Parámetro SSM con la versión del bootstrap

**Recursos Comentados (No se crearán)**:

- `FilePublishingRole`: Rol para publicar archivos en S3
- `ImagePublishingRole`: Rol para publicar imágenes en ECR
- `LookupRole`: Rol para realizar lookups en la cuenta
- `FilePublishingRoleDefaultPolicy`: Política para el rol de publicación de archivos
- `ImagePublishingRoleDefaultPolicy`: Política para el rol de publicación de imágenes
- `CloudFormationExecutionRole`: Rol de ejecución de CloudFormation

### Paso 4: Verificar la Síntesis del Stack

Antes de desplegar, verifica que el stack se sintetiza correctamente:

```bash
cdk synth
```

Este comando generará los templates de CloudFormation en la carpeta `cdk.out/`.

### Paso 5: Revisar los Cambios (Diff)

Para ver qué recursos se crearán o modificarán:

```bash
cdk diff
```

### Paso 6: Desplegar el Stack

Despliega el stack en tu cuenta y región de AWS:

```bash
cdk deploy
```

Durante el despliegue:

1. CDK subirá los assets necesarios al bucket S3 del bootstrap
2. Se creará el stack de CloudFormation `HelloCdkStack`
3. Se creará la función Lambda y su Function URL
4. Se mostrará la URL de la función en los outputs

### Paso 7: Probar la Función Lambda

Desde el navegador, simplemente abre la URL.
<img width="1915" height="440" alt="image" src="https://github.com/user-attachments/assets/8ddd7784-ad46-4b41-94b0-bb8661c55f9d" />

