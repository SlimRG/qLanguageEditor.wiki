# Compilation from source

You can use cross-compilation only on Linux System on x64 (Intel/AMD) architecture.

We recommend you to use WSL2 + Xserver for windows if you have Windows 10/11 or use virtual machine<br>
**Note: Don't ue Virtual Box - it has some bugs with SIMD instruction optimiztion**

<details>  
  <summary>Install WSL2 + X Server</summary>      

  **Windows 11 ONLY**

  1) Activate WSL <br> 
  Use PowerShell **as admin**:<br>
  ```PowerShell
  Enable-WindowsOptionalFeature -Online -FeatureName Microsoft-Windows-Subsystem-Linux
  Enable-WindowsOptionalFeature -Online -FeatureName VirtualMachinePlatform
  ``` 

  2) Reboot PC

  3) Download and install latest WSL2<br>
  [Microsoft WSL2 FOR x64](https://wslstorestorage.blob.core.windows.net/wslblob/wsl_update_x64.msi)

  4) Reboot PC

  5)  Set WSL2 as default. <br>
  Use PowerShell **as admin**:<br>
  ```PowerShell
  wsl --set-default-version 2
  ```  

  6) Install Ubuntu from Microsoft Store<br>
  [Microsoft Store](https://apps.microsoft.com/store/detail/ubuntu/9PDXGNCFSCZV) 

  7) Start Ubuntu app and install Ubuntu

  8) Install Xserver from Microsoft Store<br>
  [Microsoft Store](https://apps.microsoft.com/store/detail/windows-subsystem-for-linux-preview/9P9TQF7MRM4R)
  
  9) Run Windows Subsystem for Linux Preview, wait until command promt starts and close Terminal (needs to activate Xserver)

  10)  Reboot PC

</details> 

<details>
  <summary>Install Qt Creator</summary>
 
  **We use Ubuntu or WSL Terminal (Use Ubuntu tab)**

  1) Login as root
   ```Bash
  sudo su
  ```  
  Enter by using password

  2) Install Qt 
   ```Bash
   apt-get update && apt-get install build-essential qt5-default qtcreator qtbase5-examples qtdeclarative5-examples git mesa-common-dev -y
   ```

   3) Exit root
   ```Bash
   exit
   ```

   4) You can start Qt Creator from Start Menu like Windows app (look into folder Ubuntu) or use command:
   ```Bash
   qtcreator
   ```
</details>

<details>
  <summary>Install MXE (crossplatform compilation)</summary>
 
  **We use Ubuntu or WSL Terminal (Use Ubuntu tab)**

  1) Clone git MXE
  ```Bash
  git clone https://github.com/mxe/mxe.git
  ``` 

  2) Install dependencies
  ```Bash
  sudo apt-get update && sudo apt-get install autoconf automake autopoint bash bison bzip2 flex g++ g++-multilib gettext git gperf intltool libc6-dev-i386 libgdk-pixbuf2.0-dev libltdl-dev libssl-dev libtool-bin libxml-parser-perl lzip make openssl p7zip-full patch perl python3 python3-mako ruby sed unzip wget xz-utils python-is-python3 g++-multilib libc6-dev-i386 texinfo wine -y
  ``` 
  Enter by using password

  3) Go into MXE
  ```Bash
  cd mxe
  ``` 

  4) Open MakeFile
  ```Bash
  nano Makefile
  ``` 

  5) Add x64 platform

  Before:
  ```Bash
  MXE_TARGETS := i686-w64-mingw32.static
  ``` 

  After:
  ```Bash
  MXE_TARGETS := i686-w64-mingw32.static x86_64-w64-mingw32.static
  ``` 

  6) Compile Qt5
  ```Bash
  make qt5
  ``` 
 
  7) Have a cup of tea or coffee and wait - it takes 2-3 Hours   

</details>

# Diagram 
<img src="https://github.com/SlimRG/qLanguageEditor/blob/main/Scheme.svg">

# Code View

## MAIN FUNCTION

### MAIN FUNCTION
<details>
  <summary>int main(int argc, char *argv[])</summary>
 
  ```C++
  Main function = creates QApplication and QMainWindow

  int argc -> count of start arguments
  char* argv[] -> start arguments

  int (result) <- exit code (0 - EXIT WITH SUCCESS and 1 - EXIT WITH FAILURE)

  ```  
</details>

### MAIN WINDOW FUNCTIONS

#### ------------------
#### GRAPHIC FUNCTIONS

<details>  
  <summary>void MainWindow::setEnabledElements(bool isEnable)</summary>

  ```C++
  setEnabledElements(bool isEnable) = sets availability of main elements
  Some elements should be (dis)enable when we load/create file

  bool isEnable -> If true - elements should become enable (and disable otherwise)

  void (result) <- no output

  ```  

</details>

<details>  
  <summary>void initLangBox(QSet<QString>& langs)</summary> 

  ```C++
  initLangBox(QSet<QString>& langs) = Inizializate language combobox with langs 
  Set langBox, addButton, saveButton enable and copy langs to langBox

  langs -> QSet of languages in QLocale::name() format

  void (result) <- no output
  ``` 
</details> 

#### ------------------

<details>  
  <summary>SLOT: void on_createButton_clicked()</summary> 

  ```C++
  on_createButton_clicked() = Event when "Create file" button is clicked
  This function cleans dictionary and table widget, gets language list from BaseUtils and inizialize language combobox with this language list.

  void (result) <- no output
  ``` 
</details> 

<details>  
  <summary>SLOT: void on_addButton_clicked()</summary> 

  ```C++
  on_addButton_clicked() = Event when "Add Row" button is clicked
  This function adds new row into table widget by BaseUtils function

  void (result) <- no output
  ``` 
</details> 

<details>  
  <summary>SLOT: void on_tableWidget_itemChanged()</summary> 

  ```C++
  on_tableWidget_itemChanged() = Event when table widget's item is changed
  This function colors all dublicates of "Name" column

  void (result) <- no output
  ``` 
</details> 

<details>  
  <summary>SLOT: void on_langBox_currentTextChanged(const QString &langStr)</summary> 

  ```C++
  on_langBox_currentTextChanged(const QString &langStr) = Event when language combobox's current text changed
  This function saves translation, synchronize table widget with langStr's language

  const QString& langStr -> new selected language

  void (result) <- no output
  ``` 
</details> 

<details>  
  <summary>SLOT: void on_saveButton_clicked()</summary> 

  ```C++
  on_saveButton_clicked() = Event when "Save" button is clicked
  This function creates JSON from dictionary, compress and saves JSON to file by BaseUtils functions

  void (result) <- no output
  ``` 
</details> 

<details>  
  <summary>SLOT: void on_loadButton_clicked()</summary> 

  ```C++
  on_loadButton_clicked() = Event when "Load" button is clicked
  This function reads and decompress JSON from file, deserialize it to dictionary, inizialize language combobox with dictionary.
  All done, using BaseUtils functions.

  void (result) <- no output
  ``` 
</details> 

### BASE UTILS

#### ------------------
#### LANGUAGE FUNCTIONS

<details>  
  <summary>TDictionary</summary> 

  ```C++
  typedef QMap<QString, QMap<QString, QString>> TDictionary;
  Container for languages;
  Has architecture: ["LANGUAGE_CODE", ["TRANSLATION_NAME", "TRANSLATION_VALUE"]]
  ``` 
</details> 

<details>  
  <summary>static QSet<QString> GetAllLangs()</summary> 

  ```C++
  static QSet<QString> GetAllLangs()
  This function returns all languages in Qt system and pack them into QSet;

  QSet<QString> (result) <- [..., "en_US", "en_UK", ...]
  ``` 
</details> 

<details>  
  <summary>static void AddDicToSet(TDictionary& dic, QSet<QString>& set)</summary> 

  ```C++
  static void AddDicToSet(TDictionary& dic, QSet<QString>& set)
  This function gets all languages from TDictionary& and inserts them to QSet<QString>&

  TDictionary& dic -> Dictionary with languages
  QSet<QString>& set -> QSet where languages should be inserted 

  void (result) <- no output
  ``` 
</details> 

#### ------------------
#### FILESYSTEM FUNCTIONS

<details>  
  <summary>static QFile* OpenFile(const QString& filePath, QIODevice::OpenMode mode)</summary> 

  ```C++
  static QFile* OpenFile(const QString& filePath, QIODevice::OpenMode mode)
  This function opens file with mode
 
  const QString& filePath -> path to file

  return (result) <- link to file
  ``` 
</details> 

<details>  
  <summary>static void CloseFile(QFile* file)</summary> 

  ```C++
  static void CloseFile(QFile* file)
  This function closes file and free link
 
  QFile* file -> link to opened QFile

  void (result) <- no output
  ``` 
</details> 

#### ------------------
#### JSON FUNCTIONS

<details>  
  <summary>static bool ParseJSON(const QJsonDocument& jDoc, TDictionary& dic)(QFile* file)</summary> 

  ```C++
  static bool ParseJSON(const QJsonDocument& jDoc, TDictionary& dic)
  This function reads jDoc to dic
 
  const QJsonDocument& jDoc -> JSON document to read
  TDictionary& dic -> dic where should save

  bool (result) <- true if all goes good, false else.
  ``` 
</details> 

<details>  
  <summary>static void SerializeJSON(QJsonDocument& jDoc, TDictionary& dic)</summary> 

  ```C++
  static void SerializeJSON(QJsonDocument& jDoc, TDictionary& dic)
  This function reads dic to jDoc
 
  TDictionary& dic -> dic to read
  const QJsonDocument& jDoc -> JSON document where should save

  void (result) <- no output
  ``` 
</details> 

#### ------------------
#### TABLE WIDGET FUNCTIONS

<details>  
  <summary>static void SaveTranslations(TDictionary& dictionary, QTableWidget& tw, const QString& lang)</summary> 

  ```C++
  static void SaveTranslations(TDictionary& dictionary, QTableWidget& tw, const QString& lang)
  This function saves translations from tw to dictionary.
 
  TDictionary& dictionary -> dictionary where we save translations
  QTableWidget& tw -> QTableWidget with translations to save
  const QString& lang -> language name

  void (result) <- no output
  ``` 
</details> 

<details>  
  <summary>static void SyncTable(TDictionary& dictionary, QTableWidget& tw, const QString& lang)</summary> 

  ```C++
  static void SyncTable(TDictionary& dictionary, QTableWidget& tw, const QString& lang)
  This function saves translations from dictionary to tw.
 
  TDictionary& dictionary -> dictionary where we get translations
  QTableWidget& tw -> QTableWidget where we save translations
  const QString& lang -> language name

  void (result) <- no output
  ``` 
</details> 

<details>  
  <summary>static void ColorTable(QTableWidget& tw, const QBrush& brush)</summary> 

  ```C++
  static void ColorTable(QTableWidget& tw, const QBrush& brush)
  This function sets all elements backgrounds to brush
 
  QTableWidget& tw -> QTableWidget with translations
  const QBrush& brush -> QBrush for elements background 

  void (result) <- no output
  ``` 
</details> 

<details>  
  <summary>static void ColorDuplicatesInTable(QTableWidget& tw, const QBrush& brush)</summary> 

  ```C++
  static void ColorDuplicatesInTable(QTableWidget& tw, const QBrush& brush)
  This function colors duplications background
 
  QTableWidget& tw -> QTableWidget with translations
  const QBrush& brush -> QBrush for elements background 

  void (result) <- no output
  ``` 
</details> 

<details>  
  <summary>static void AddRow(QTableWidget& tw)</summary> 

  ```C++
  static void AddRow(QTableWidget& tw)
  This function adds new empty row in tw
 
  QTableWidget& tw -> QTableWidget with translations

  void (result) <- no output
  ``` 
</details> 