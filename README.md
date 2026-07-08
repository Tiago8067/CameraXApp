# CameraXApp

Aplicação Android desenvolvida em Kotlin com o objetivo de explorar a biblioteca **CameraX** através de um tutorial prático.

O projeto foi criado de raiz no Android Studio e permite utilizar vários casos de uso da câmara, nomeadamente:

- apresentação do preview da câmara;
- pedido de permissões em tempo de execução;
- captura de fotografias;
- gravação de vídeos;
- análise de frames em tempo real;
- armazenamento de imagens e vídeos no MediaStore;
- validação dos ficheiros capturados através do Google Photos.

---

## 1. Objetivo do projeto

O objetivo deste projeto foi implementar uma aplicação Android simples para testar os principais use cases da biblioteca **CameraX**.

A aplicação permite ao utilizador:

- abrir a câmara;
- visualizar a imagem da câmara em tempo real;
- tirar fotografias;
- gravar vídeos;
- guardar os ficheiros capturados no dispositivo;
- visualizar os ficheiros através do Google Photos;
- analisar frames da câmara em tempo real através do Logcat.

Este projeto teve também como objetivo compreender a configuração de um projeto Android moderno, incluindo permissões, dependências Gradle, ViewBinding, XML Layouts e integração com o ciclo de vida da Activity.

---

## 2. Tecnologias utilizadas

Foram utilizadas as seguintes tecnologias e ferramentas:

- Android Studio
- Kotlin
- XML Layouts
- ViewBinding
- CameraX
- MediaStore
- Android Emulator
- Google Photos
- Gradle
- AppCompat
- ConstraintLayout

---

## 3. Estrutura principal do projeto

A estrutura principal do projeto ficou organizada da seguinte forma:

```text
CameraXApp/
│
├── app/
│   └── src/
│       └── main/
│           ├── java/
│           │   └── com/
│           │       └── android/
│           │           └── example/
│           │               └── cameraxapp/
│           │                   └── MainActivity.kt
│           │
│           ├── res/
│           │   ├── layout/
│           │   │   └── activity_main.xml
│           │   │
│           │   ├── values/
│           │   │   ├── colors.xml
│           │   │   ├── strings.xml
│           │   │   └── themes.xml
│           │   │
│           │   └── xml/
│           │       ├── backup_rules.xml
│           │       └── data_extraction_rules.xml
│           │
│           └── AndroidManifest.xml
│
├── build.gradle
├── settings.gradle
├── gradle.properties
├── gradlew
├── gradlew.bat
└── README.md
```

---

## 4. Configuração do projeto

O projeto foi criado com as seguintes configurações:

```text
Name: CameraXApp
Package name: com.android.example.cameraxapp
Language: Kotlin
Minimum SDK: API 21
Build configuration language: Groovy DSL
```

A escolha de **Groovy DSL** foi feita para alinhar o projeto com o tutorial seguido, uma vez que os exemplos do tutorial utilizavam sintaxe Gradle em Groovy.

---

## 5. Dependências principais

No ficheiro `app/build.gradle`, foram adicionadas as dependências necessárias para utilizar CameraX, AppCompat, ConstraintLayout e ViewBinding.

Exemplo das dependências CameraX utilizadas:

```gradle
def camerax_version = "1.2.2"

implementation "androidx.camera:camera-core:${camerax_version}"
implementation "androidx.camera:camera-camera2:${camerax_version}"
implementation "androidx.camera:camera-lifecycle:${camerax_version}"
implementation "androidx.camera:camera-video:${camerax_version}"
implementation "androidx.camera:camera-view:${camerax_version}"
implementation "androidx.camera:camera-extensions:${camerax_version}"
```

Também foi ativado o ViewBinding:

```gradle
buildFeatures {
    viewBinding true
}
```

---

## 6. Permissões utilizadas

Para a aplicação conseguir utilizar a câmara, o microfone e o armazenamento em versões antigas do Android, foram adicionadas permissões no `AndroidManifest.xml`.

```xml
<uses-feature android:name="android.hardware.camera.any" />

<uses-permission android:name="android.permission.CAMERA" />
<uses-permission android:name="android.permission.RECORD_AUDIO" />
<uses-permission
    android:name="android.permission.WRITE_EXTERNAL_STORAGE"
    android:maxSdkVersion="28" />
```

A permissão:

```xml
<uses-feature android:name="android.hardware.camera.any" />
```

indica que a aplicação necessita de uma câmara, podendo ser frontal ou traseira.

As permissões de câmara e microfone são pedidas em tempo de execução através de:

```kotlin
ActivityResultContracts.RequestMultiplePermissions()
```

---

## 7. Layout da aplicação

A interface foi criada com XML, utilizando `ConstraintLayout`.

O layout principal encontra-se em:

```text
app/src/main/res/layout/activity_main.xml
```

A interface contém:

- um `PreviewView` para mostrar a imagem da câmara;
- um botão para tirar fotografia;
- um botão para iniciar/parar gravação de vídeo;
- uma `Guideline` vertical para alinhar os botões.

Estrutura principal do layout:

```xml
<androidx.camera.view.PreviewView
    android:id="@+id/viewFinder"
    android:layout_width="match_parent"
    android:layout_height="match_parent" />

<Button
    android:id="@+id/image_capture_button"
    android:layout_width="110dp"
    android:layout_height="110dp"
    android:text="@string/take_photo" />

<Button
    android:id="@+id/video_capture_button"
    android:layout_width="110dp"
    android:layout_height="110dp"
    android:text="@string/start_capture" />
```

As strings utilizadas foram definidas em `strings.xml`:

```xml
<resources>
    <string name="app_name">CameraXApp</string>
    <string name="take_photo">Take Photo</string>
    <string name="start_capture">Start Capture</string>
    <string name="stop_capture">Stop Capture</string>
</resources>
```

---

## 8. Funcionalidades implementadas

### 8.1 Preview da câmara

A primeira funcionalidade implementada foi o preview da câmara.

Para isso foi utilizado o use case `Preview` do CameraX.

O preview permite apresentar no ecrã aquilo que a câmara está a captar em tempo real.

A ligação do preview à câmara é feita através de:

```kotlin
val preview = Preview.Builder()
    .build()
    .also {
        it.setSurfaceProvider(viewBinding.viewFinder.surfaceProvider)
    }
```

O `ProcessCameraProvider` foi utilizado para associar os use cases da câmara ao ciclo de vida da `MainActivity`.

```kotlin
val cameraProviderFuture = ProcessCameraProvider.getInstance(this)
```

Depois, os use cases são ligados através de:

```kotlin
cameraProvider.bindToLifecycle(
    this,
    cameraSelector,
    preview
)
```

Resultado:

```text
Preview da câmara a funcionar corretamente no emulador.
```

---

### 8.2 Captura de fotografias

Foi implementado o use case `ImageCapture`.

Esta funcionalidade permite tirar fotografias ao carregar no botão:

```text
Take Photo
```

O método responsável pela captura é:

```kotlin
private fun takePhoto()
```

Neste método:

1. é obtida uma referência ao `ImageCapture`;
2. é criado um nome único com base na data/hora;
3. são criados os metadados através de `ContentValues`;
4. é criado um `OutputFileOptions`;
5. a imagem é capturada e guardada no `MediaStore`;
6. é apresentada uma mensagem de sucesso ao utilizador.

As imagens são guardadas em:

```text
Pictures/CameraX-Image
```

Exemplo da mensagem apresentada após captura bem-sucedida:

```text
Photo capture succeeded: content://media/external/images/media/...
```

As fotografias foram validadas na aplicação Google Photos, onde apareceu a pasta:

```text
CameraX-Image
```

---

### 8.3 Análise de frames em tempo real

Foi implementado o use case `ImageAnalysis`.

Esta funcionalidade permite analisar frames da câmara em tempo real.

Foi criada a classe interna:

```kotlin
private class LuminosityAnalyzer(private val listener: LumaListener) : ImageAnalysis.Analyzer
```

Esta classe calcula a luminosidade média da imagem através dos bytes do frame recebido.

O resultado é escrito no Logcat com mensagens semelhantes a:

```text
Average luminosity: 109.87
Average luminosity: 110.12
Average luminosity: 110.01
```

Esta funcionalidade demonstra como é possível processar imagens em tempo real com CameraX, podendo servir de base para funcionalidades mais avançadas como:

- deteção de objetos;
- leitura de códigos QR;
- reconhecimento facial;
- classificação de imagens;
- integração com modelos de Machine Learning.

---

### 8.4 Gravação de vídeo

Foi implementado o use case `VideoCapture`.

Esta funcionalidade permite gravar vídeos através do botão:

```text
Start Capture
```

Quando a gravação começa, o texto do botão muda para:

```text
Stop Capture
```

Ao clicar novamente, a gravação é finalizada e o vídeo é guardado no dispositivo.

Os vídeos são guardados em:

```text
Movies/CameraX-Video
```

A gravação utiliza:

```kotlin
Recorder
VideoCapture
MediaStoreOutputOptions
VideoRecordEvent
```

Exemplo da mensagem apresentada após gravação bem-sucedida:

```text
Video capture succeeded: content://media/external/video/media/...
```

Os vídeos foram validados na aplicação Google Photos, onde apareceu a pasta:

```text
CameraX-Video
```

---

### 8.5 Combinação de use cases

Na fase final, foi testada a combinação:

```text
Preview + ImageCapture + VideoCapture
```

Esta combinação permite:

- ver o preview da câmara;
- iniciar gravação de vídeo;
- tirar fotografias durante a gravação;
- terminar a gravação;
- guardar tanto fotografias como vídeos.

Para permitir melhor compatibilidade na qualidade de vídeo, foi utilizada uma estratégia de fallback:

```kotlin
.setQualitySelector(
    QualitySelector.from(
        Quality.HIGHEST,
        FallbackStrategy.higherQualityOrLowerThan(Quality.SD)
    )
)
```

Esta estratégia permite que o CameraX escolha uma resolução suportada caso a qualidade máxima não seja compatível com a combinação de use cases ativa.

Na versão final combinada, o `ImageAnalysis` não ficou ativo ao mesmo tempo, porque a combinação:

```text
Preview + ImageCapture + VideoCapture + ImageAnalysis
```

não é suportada de forma geral em todos os dispositivos.

---

## 9. Ficheiros principais alterados

### 9.1 MainActivity.kt

Este é o ficheiro principal da aplicação.

Contém:

- pedido de permissões;
- inicialização do ViewBinding;
- inicialização da câmara;
- preview;
- captura de fotografias;
- análise de luminosidade;
- gravação de vídeo;
- gestão do ciclo de vida da câmara;
- encerramento do executor da câmara.

Localização:

```text
app/src/main/java/com/android/example/cameraxapp/MainActivity.kt
```

---

### 9.2 activity_main.xml

Define a interface da aplicação.

Contém:

- `PreviewView`;
- botão de fotografia;
- botão de vídeo;
- guideline para alinhamento.

Localização:

```text
app/src/main/res/layout/activity_main.xml
```

---

### 9.3 AndroidManifest.xml

Contém as permissões necessárias e a configuração da `MainActivity`.

Localização:

```text
app/src/main/AndroidManifest.xml
```

---

### 9.4 build.gradle

Contém as dependências do projeto, incluindo as dependências do CameraX.

Localização:

```text
app/build.gradle
```

---

### 9.5 libs.versions.toml

Contém as versões de algumas bibliotecas usadas pelo projeto.

Localização:

```text
gradle/libs.versions.toml
```

---

## 10. Problemas encontrados e soluções aplicadas

Durante o desenvolvimento foram encontrados vários problemas de configuração e compatibilidade.

---

### 10.1 Projeto criado inicialmente com Compose

Inicialmente, o projeto estava configurado com Jetpack Compose.

No entanto, o tutorial utilizado usa:

```text
XML Layouts + ViewBinding
```

Por isso, foi necessário remover ficheiros e dependências relacionadas com Compose.

Foram removidos ficheiros como:

```text
ui/theme/Color.kt
ui/theme/Theme.kt
ui/theme/Type.kt
```

Também foram removidas dependências Compose do `build.gradle`.

Isto evitou erros relacionados com imports como:

```kotlin
import androidx.compose.ui.graphics.Color
```

---

### 10.2 Diferença entre Kotlin DSL e Groovy DSL

Inicialmente, o projeto utilizava `build.gradle.kts`, ou seja, Kotlin DSL.

O tutorial, no entanto, apresentava exemplos em Groovy DSL:

```gradle
def camerax_version = "1.2.2"
implementation "androidx.camera:camera-core:${camerax_version}"
viewBinding true
```

Em Kotlin DSL, a sintaxe seria diferente:

```kotlin
val cameraxVersion = "1.2.2"
implementation("androidx.camera:camera-core:$cameraxVersion")
viewBinding = true
```

Para simplificar e seguir o tutorial com menos adaptações, o projeto foi recriado usando Groovy DSL.

---

### 10.3 Erro com dependências AndroidX e compileSdk

Foi encontrado o seguinte erro:

```text
Dependency 'androidx.core:core:1.19.0' requires libraries and applications that depend on it to compile against version 37 or later of the Android APIs.
```

A aplicação estava inicialmente com `compileSdk 36`.

A solução aplicada foi alterar para:

```gradle
compileSdk 37
```

Isto resolveu o problema de compatibilidade com o `compileSdk`.

---

### 10.4 Erro com minSdk e AndroidX Core

Depois surgiu o erro:

```text
uses-sdk:minSdkVersion 21 cannot be smaller than version 23 declared in library [androidx.core:core:1.19.0]
```

O tutorial utiliza:

```gradle
minSdk 21
```

Mas algumas versões recentes de bibliotecas AndroidX exigiam:

```text
minSdk 23
```

Para manter o projeto compatível com o tutorial, foi ajustada a versão do `core-ktx`.

No ficheiro `libs.versions.toml`, foi utilizada uma versão compatível:

```toml
coreKtx = "1.13.1"
```

---

### 10.5 Erro com Lifecycle ViewModel

Foi encontrado também um erro relacionado com:

```text
androidx.lifecycle:lifecycle-viewmodel:2.10.0
```

A versão `2.10.0` exigia `minSdk 23`.

A solução foi baixar a versão do Lifecycle para uma versão compatível com `minSdk 21`:

```toml
lifecycleRuntimeKtx = "2.8.7"
```

---

### 10.6 Erro com plugin Kotlin

Foi encontrado um erro relacionado com o plugin:

```text
org.jetbrains.kotlin.android
```

O erro indicava:

```text
Cannot add extension with name 'kotlin', as there is an extension already registered with that name.
```

Para resolver, foi removido o plugin Kotlin Android explícito do `app/build.gradle`, deixando apenas:

```gradle
plugins {
    alias(libs.plugins.android.application)
}
```

Desta forma, o projeto deixou de tentar aplicar o plugin Kotlin de forma duplicada.

---

### 10.7 Crash inicial da aplicação

Em determinada fase, a aplicação compilava, mas ao abrir no emulador fechava imediatamente.

Uma das causas analisadas foi o tema da aplicação.

Como a `MainActivity` herda de:

```kotlin
AppCompatActivity
```

foi necessário garantir que o tema era compatível com AppCompat.

O tema foi configurado em `themes.xml` da seguinte forma:

```xml
<style name="Theme.CameraXApp" parent="Theme.AppCompat.DayNight.NoActionBar">
    <item name="android:windowNoTitle">true</item>
    <item name="android:windowActionBar">false</item>
</style>
```

No `AndroidManifest.xml`, o tema foi associado à aplicação:

```xml
android:theme="@style/Theme.CameraXApp"
```

Após esta correção, a aplicação passou a abrir corretamente.

---

### 10.8 Aviso sobre Android 16 KB Alignment

Durante a execução apareceu o aviso:

```text
APK app-debug.apk is not compatible with 16 KB devices.
```

O aviso indicava que algumas bibliotecas nativas não estavam alinhadas com dispositivos que usam page size de 16 KB.

Este aviso não impediu a execução da aplicação no emulador utilizado.

Como o projeto tem objetivo académico/tutorial, o aviso foi registado, mas não bloqueou o desenvolvimento.

Para uma futura versão de produção, seria recomendável:

- atualizar as dependências CameraX;
- testar com versões mais recentes;
- validar compatibilidade com dispositivos Android recentes;
- garantir suporte a 16 KB page size.

---

### 10.9 Limitações do emulador

O tutorial refere que algumas combinações de use cases podem não funcionar corretamente em todos os emuladores ou dispositivos.

Durante o projeto, foram testadas com sucesso as seguintes combinações:

```text
Preview
Preview + ImageCapture
Preview + ImageAnalysis
Preview + VideoCapture
Preview + ImageCapture + VideoCapture
```

A combinação completa:

```text
Preview + ImageCapture + VideoCapture + ImageAnalysis
```

não foi mantida na versão final, uma vez que pode não ser suportada em todos os dispositivos.

---

## 11. Testes realizados

Foram realizados vários testes no Android Emulator.

| Funcionalidade | Resultado |
|---|---|
| Criação do projeto | OK |
| Configuração Gradle | OK |
| Pedido de permissões | OK |
| Preview da câmara | OK |
| Captura de fotografia | OK |
| Guardar imagem no MediaStore | OK |
| Visualização das imagens no Google Photos | OK |
| Análise de luminosidade no Logcat | OK |
| Gravação de vídeo | OK |
| Guardar vídeo no MediaStore | OK |
| Visualização dos vídeos no Google Photos | OK |
| Captura de fotografia durante gravação de vídeo | OK |

---

## 12. Validação dos resultados

A validação foi feita através de:

### 12.1 Toasts da aplicação

Foram apresentadas mensagens como:

```text
Photo capture succeeded: content://media/external/images/media/...
```

e:

```text
Video capture succeeded: content://media/external/video/media/...
```

Estas mensagens confirmam que os ficheiros foram guardados com sucesso.

---

### 12.2 Logcat

O Logcat foi usado para validar:

- erros de permissões;
- erros de ligação aos use cases;
- sucesso da captura de fotografia;
- sucesso da gravação de vídeo;
- análise de luminosidade.

Exemplo de logs do `ImageAnalysis`:

```text
Average luminosity: 109.87
Average luminosity: 110.12
Average luminosity: 110.01
```

---

### 12.3 Google Photos

A aplicação Google Photos foi usada para validar visualmente os ficheiros capturados.

Foram criadas as pastas:

```text
CameraX-Image
CameraX-Video
```

Na pasta `CameraX-Image` ficaram guardadas as fotografias.

Na pasta `CameraX-Video` ficaram guardados os vídeos.

---

## 13. Estado final da aplicação

No estado final, a aplicação permite:

- pedir permissões ao utilizador;
- abrir a câmara;
- mostrar preview em tempo real;
- tirar fotografias;
- gravar vídeos;
- tirar fotografias durante a gravação de vídeo;
- guardar os ficheiros no MediaStore;
- visualizar os ficheiros capturados no Google Photos.

A aplicação utiliza a combinação:

```text
Preview + ImageCapture + VideoCapture
```

O `ImageAnalysis` foi implementado e testado separadamente, mas não ficou ativo na combinação final com vídeo e fotografia.

---

## 14. Possíveis melhorias futuras

Algumas melhorias possíveis para este projeto seriam:

- adicionar botão para alternar entre câmara traseira e frontal;
- adicionar flash;
- adicionar zoom;
- adicionar foco por toque;
- mostrar uma miniatura da última foto ou vídeo capturado;
- criar uma galeria dentro da própria aplicação;
- melhorar o design dos botões;
- adicionar animações à interface;
- adicionar tratamento de erros mais detalhado;
- separar responsabilidades em classes diferentes;
- atualizar a versão do CameraX;
- testar a aplicação num dispositivo físico real;
- integrar ImageAnalysis com Machine Learning;
- adicionar leitura de QR Code;
- adicionar deteção de objetos;
- adicionar reconhecimento facial;
- permitir pausar e retomar gravações de vídeo.

---

## 15. Conclusão

Este projeto permitiu implementar, testar e compreender os principais use cases da biblioteca CameraX.

Foram implementadas funcionalidades essenciais de uma aplicação de câmara:

```text
Preview
ImageCapture
ImageAnalysis
VideoCapture
Preview + ImageCapture + VideoCapture
```

Além da implementação funcional, foram também ultrapassados vários problemas de configuração relacionados com:

- Gradle;
- versões de dependências AndroidX;
- minSdk;
- compileSdk;
- Compose;
- ViewBinding;
- AppCompat;
- permissões;
- compatibilidade do emulador.

No final, a aplicação ficou funcional e foi validada com sucesso no Android Emulator, tanto através da interface da aplicação como através do Google Photos e do Logcat.

---

## 16. Resumo final

```text
Projeto: CameraXApp
Linguagem: Kotlin
Interface: XML + ViewBinding
Biblioteca principal: CameraX
Estado: Concluído com sucesso
```

Funcionalidades concluídas:

```text
[OK] Permissões
[OK] Preview da câmara
[OK] Captura de fotografias
[OK] Armazenamento de imagens
[OK] Análise de luminosidade
[OK] Gravação de vídeo
[OK] Armazenamento de vídeos
[OK] Combinação Preview + ImageCapture + VideoCapture
```