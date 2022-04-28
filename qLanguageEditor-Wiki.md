# IDE Installation

* Windows
* Linux
* MacOS 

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
  This function save translation, synchronize table widget with langStr's language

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

### BaseUtils

