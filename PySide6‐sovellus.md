Qt-yhtiö julkaisee Pyhton-pohjaisten Qt-sovellusten luontia varten PySide-kirjastoa. Sen avulla alunperin C++ ympäristöön tarkoitetut käyttöliittymäkomponentit saadaan toimimaan Python sovelluksessa. Käyttöliittymä voidaan luoda puhtaasti koodaamalla tai siten, että käyttöliittymä piirretään QtDesigner tai QtCreator ohjelmien avulla. Ohjelmat tuottavat XML-pohjaisia käyttöliittymän kuvaustiedostoja. Microsoftin vastine tähän työhön on XAML, jota käsiteltiin WPF-sovellusten yhteydessä.


## Käyttöliittymätiedostot
Sovellus voi käyttää käyttöliittymätiedostoa käyttöliittymän piirtämiseen tai käyttöliittymätiedosto voidaan kääntää Pyhton-koodiksi, jossa elementit ovat suoraan käytettävissä ja suurin osa IntelliSense-ohjeista on ohjelmoijan käytettävissä.

Seuraavassa esimerkissä on yksinkertainen käyttöliittymän .ui-kuvaustiedoston alku:
```Python
´´´
<?xml version="1.0" encoding="UTF-8"?>
<ui version="4.0">
 <class>MainWindow</class>
 <widget class="QMainWindow" name="MainWindow">
  <property name="geometry">
   <rect>
    <x>0</x>
    <y>0</y>
    <width>800</width>
    <height>600</height>
   </rect>
  </property>
  <property name="windowTitle">
   <string>MainWindow</string>
  </property>
  <widget class="QWidget" name="centralwidget">
   <widget class="QPushButton" name="pushButton">
    <property name="geometry">
     <rect>
      <x>140</x>
      <y>20</y>
      <width>75</width>
      <height>23</height>
     </rect>
    </property>
    <property name="text">
     <string>PushButton</string>
    </property>
   </widget>
   <widget class="QLineEdit" name="lineEdit">
```
Käyttöliittymä koostuu ikkunoista, joiden sisällä on ns. Vimpaimia (widget). Koodissa on määritelty sovelluksen pääikkuna (MainWindow) ja sen sisällä 


Käyttöliittymätiedoston avulla voidaan luoda sovellus seuraavan koodin avulla:

```Python# PYSIDE6-MALLINE SOVELLUKSEN PÄÄIKKUNAN LUOMISEEN
# ================================================

# KIRJASTOJEN JA MODUULIEN LATAUKSET
 # --------------------------------

import os # Tarvitaan mm. hakemistopolkujen käsittelly
import sys # Tarvitaan sovelluksen argumenttien käsittelyyn
from PySide6 import QtCore, QtWidgets # Täekeimmät Qt:n moduulit 
from PySide6.QtUiTools import QUiLoader # Tarvitaan käyttö

# KÄYTTÖLIITTYMÄN LUOMINEN
# ------------------------

# Luodaan käyttöliittymätiedoston lataajaobjekti QUiLoader-luokasta
loader = QUiLoader()

# Määritellään sovellusobjekti
app = QtWidgets.QApplication(sys.argv)

# Luodaan pääikkunan objekti ui-tiedoston perustella, pääikkunalla ei ole isäntäobjekti
window = loader.load("mainWindow.ui", None)

# Asetstaan pääikkunan nimi
window.setWindowTitle("TÄMÄ ON PÄÄIKKUNA")

# Luodaan osoitin (pointer), joka viittaa käyttöliittymän elementtymän 
label = window.findChild(QtWidgets.QLabel, "label")

statusBar = window.findChild(QtWidgets.QStatusBar, "statusbar")
statusBar.showMessage("Kaikki hyvin", -1)
label.setText("Muutettu teksiä")


# Määritellään ikkuna näyväksi
window.show()

# Ajetaan sovellus, tämä luo tapahtumankäsittelijän (event loop)
# # Python 2 sovelluksissa komento on app. exec_(), tuettu edelleen
app.exec()
```

> ⚠️  Jos VisualStudio Codessa on koodin analysointi käytössä, esim. tietotyyppitarkistusten takia, edellinen koodi merkitään virheelliseksi. Kun se on pois käytöstä, koodi toimii. Jos tarkistus halutaan pitää käytössä on tarkistettava, että osoitin palauttaa muun kuin tyhjän arvon. Seuraavassa koodikatkelmassa tarkistus on päällä. Asetus löytyy: Extensions-Pylance-Manage-Python>Analysis: TypeCheckingMode

```Python
# Luodaan osoitin (pointer), joka viittaa käyttöliittymän elementtiin label
label = window.findChild(QtWidgets.QLabel, 'label')

# Tarkistetaan, että elementti on olemassa
if label != None:

    # Muutetaan label-elementin sisältö
    label.setText('Muutettu tekstiä')
```

## Python-tiedostoksi käännetty käyttöliittymä
Joskus on helpompa käsitellä käyttö
komennolla `Pyside6-uic mainWindow.ui -o ui_MainWindow.py`. Konvertoidun tiedo
```Python
```

