Qt-yhtiö julkaisee Pyhton-pohjaisten Qt-sovellusten luontia varten PySide-kirjastoa. Sen avulla alunperin C++ ympäristöön tarkoitetut käyttöliittymäkomponentit saadaan toimimaan Python sovelluksessa. Käyttöliittymä voidaan luoda puhtaasti koodaamalla tai siten, että käyttöliittymä piirretään QtDesigner tai QtCreator ohjelmien avulla. Ohjelmat tuottavat XML-pohjaisia käyttöliittymän kuvaustiedostoja. Microsoftin vastine tähän työhön on XAML, jota käsiteltiin WPF-sovellusten yhteydessä.


## Käyttöliittymätiedostot
Sovellus voi käyttää käyttöliittymätiedostoa käyttöliittymän piirtämiseen tai käyttöliittymätiedosto voidaan kääntää Pyhton-koodiksi, jossa elementit ovat suoraan käytettävissä ja suurin osa IntelliSense-ohjeista on ohjelmoijan käytettävissä.

Seuraavassa esimerkissä on yksinkertainen käyttöliittymän `.ui`-kuvaustiedoston alku:
```Python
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
Käyttöliittymä koostuu ikkunoista, joiden sisällä on ns. vimpaimia (widget). Koodissa on määritelty sovelluksen pääikkuna (MainWindow) ja sen sisällä oleva tekstiruutu. Qt:ssa niitä kutsutaan QLineEdit-elementeiksi. Elementille on annettu nimeksi `lineEdit`.

Käyttöliittymätiedoston avulla voidaan luoda sovellus seuraavan koodin avulla:

```Python 
# PYSIDE6-MALLINE SOVELLUKSEN PÄÄIKKUNAN LUOMISEEN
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
Joskus on helpompaa käsitellä käyttöliittymäelementtejä suoraan Python-objekteina. Käyttöliittymätiedosto konvertoidaan
komennolla `Pyside6-uic mainWindow.ui -o ui_MainWindow.py`. Konvertoidun tiedoston alku näyttää seuraavalta:
```Python
# Form generated from reading UI file 'mainWindow.ui'
# ===================================================

# Tarvittavat kirjastot, tulevat automaattisesti ei-käytetyt poistettu
from PySide6.QtCore import (QCoreApplication, QMetaObject, QRect)
from PySide6.QtWidgets import (QLabel, QLineEdit, QMenuBar, QPushButton, QStatusBar, QWidget)

# Luokka, josta luodaan varsinaisen ohjelman pääikkuna
class Ui_MainWindow(object):
    def setupUi(self, MainWindow):
        if not MainWindow.objectName():
            MainWindow.setObjectName(u"MainWindow")
        MainWindow.resize(800, 600)
        self.centralwidget = QWidget(MainWindow)
        self.centralwidget.setObjectName(u"centralwidget")
        self.lineEdit = QLineEdit(self.centralwidget)
        self.lineEdit.setObjectName(u"lineEdit")
        self.lineEdit.setGeometry(QRect(20, 20, 113, 20))
        self.label = QLabel(self.centralwidget)
        self.label.setObjectName(u"label")
        self.label.setGeometry(QRect(20, 50, 111, 16))
        self.pushButton = QPushButton(self.centralwidget)
        self.pushButton.setObjectName(u"pushButton")
        self.pushButton.setGeometry(QRect(160, 20, 75, 23))
        MainWindow.setCentralWidget(self.centralwidget)
        self.menubar = QMenuBar(MainWindow)
        self.menubar.setObjectName(u"menubar")
        self.menubar.setGeometry(QRect(0, 0, 800, 21))
        MainWindow.setMenuBar(self.menubar)
        self.statusbar = QStatusBar(MainWindow)
        self.statusbar.setObjectName(u"statusbar")
        MainWindow.setStatusBar(self.statusbar)

        self.retranslateUi(MainWindow)

        QMetaObject.connectSlotsByName(MainWindow)
    
    def retranslateUi(self, MainWindow):
        MainWindow.setWindowTitle(QCoreApplication.translate("MainWindow", u"MainWindow", None))
        self.label.setText(QCoreApplication.translate("MainWindow", u"TextLabel", None))
        self.pushButton.setText(QCoreApplication.translate("MainWindow", u"PushButton", None))
```

Koodissa määritellään elementtien tyypit ja nimet sekä niiden sijainti ja koko tulevassa ikkunaobjektissa. Esim. `self.pushButton.setGeometry(QRect(160, 20, 75, 23))` määrittlee painikkeen sijainnin: vasemman yläkulman koordinaatit ikkunassa ovat x: 160 px, Y: 20 px, leveys 75 px ja korkeus 23 px. Määritykset tallentuvat luokkaan, jossa on metodi setupUi, joka mahdollistaa elementtien käsittelyn. Varsinainen pääohjelma perii tämän luokan ja kutsuu `setupUi`-metodia

Varsinaisessa pääohjelmassa luodaan ikkunaolio. Sen tekemiseen tehdään uusi luokka, joka perii sekä `QMainWindow` että edellisen koodin `Ui_MainWindow` luokat. Tämän luokan konstruktori kutsuu sitten setupUi-metodia. Pääohjelma luo sovelluksen `QApplication`-luokasta. Ikkuna on muistettava tehdä näkyväksi, koska Qt:ssa ikkunat ovat oletuksena piilotettuja (hidden). Koodi päättyy tapahtumankäsittelijän (event loop / event handler) käynnistämiseen.
```Python
# PYSIDE6-MALLINE SOVELLUKSEN PÄÄIKKUNAN LUOMISEEN
# KÄÄNNETYSTÄ KÄYTTÖLIITTYMÄTIEDOSTOSTA (MainWindow.py)
# =====================================================

# KIRJASTOJEN JA MODUULIEN LATAUKSET
# ----------------------------------
import os # Polkumääritykset
import sys # Käynnistysargumentit

from PySide6 import QtWidgets # Qt-vimpaimet
from MainWindow import Ui_MainWindow # Käännetyn käyttöliittymän luokka

# Määritellään luokka, joka perii QMainWindow- ja Ui_MainWindow-luokan
class MainWindow(QtWidgets.QMainWindow, Ui_MainWindow):
    """A class for creating main window for the application"""
    
    # Määritellään olionmuodostin ja kutsutaan yliluokkien muodostimia
    def __init__(self):
        super().__init__()

        # Kutsutaa käyttöliittymän muodostusmetodia setupUi
        self.setupUi(self)

# Luodaan sovellus
app = QtWidgets.QApplication(sys.argv)

# Luodaan objekti pääikkunalle ja tehdään siitä näkyvä
window = MainWindow()
window.show()

# Käynnistetään sovellus ja tapahtumienkäsittelijä
app.exec()
```
Seuraavassa esimerkissä on kokonainen Pythoniksi käännetty käyttöliittymä, jossa on signal-slot-rakenne ja tyylimääritys sekä lisättyjä kommenneja:
 
```Python
# -*- coding: utf-8 -*-

################################################################################
## Form generated from reading UI file 'mainWindow.ui'
##
## Created by: Qt User Interface Compiler version 6.8.0
##
## WARNING! All changes made in this file will be lost when recompiling UI file!
################################################################################

from PySide6.QtCore import (QCoreApplication, QDate, QDateTime, QLocale,
    QMetaObject, QObject, QPoint, QRect,
    QSize, QTime, QUrl, Qt)
from PySide6.QtGui import (QBrush, QColor, QConicalGradient, QCursor,
    QFont, QFontDatabase, QGradient, QIcon,
    QImage, QKeySequence, QLinearGradient, QPainter,
    QPalette, QPixmap, QRadialGradient, QTransform)
from PySide6.QtWidgets import (QApplication, QLabel, QLineEdit, QMainWindow,
    QMenuBar, QPushButton, QSizePolicy, QStatusBar,
    QWidget)

class Ui_MainWindow(object):

    # Luodaan pääikkuna
    def setupUi(self, MainWindow):
        if not MainWindow.objectName():
            MainWindow.setObjectName(u"MainWindow")
        MainWindow.resize(800, 600)

        # Määritellään päävimpain, jonka sisälle muut vimpaimet sijoitetaan
        self.centralwidget = QWidget(MainWindow)
        self.centralwidget.setObjectName(u"centralwidget")

        # Määritellään käyttöliittymäelementit isäntäobjektin sisälle
        self.pushButton = QPushButton(self.centralwidget)
        self.pushButton.setObjectName(u"pushButton")
        self.pushButton.setGeometry(QRect(140, 20, 75, 23))
        self.lineEdit = QLineEdit(self.centralwidget)
        self.lineEdit.setObjectName(u"lineEdit")
        self.lineEdit.setGeometry(QRect(10, 20, 113, 20))
        self.label = QLabel(self.centralwidget)
        self.label.setObjectName(u"label")
        self.label.setGeometry(QRect(10, 80, 121, 16))
        self.TulostapushButton = QPushButton(self.centralwidget)
        self.TulostapushButton.setObjectName(u"TulostapushButton")
        self.TulostapushButton.setGeometry(QRect(250, 20, 75, 23))

        # tehdään oletusfontista poikkeava fonttiasentus
        font = QFont()
        font.setFamilies([u"MV Boli"])
        font.setPointSize(10)

        # Käytetään fonttiasentusta painikkeessa
        self.TulostapushButton.setFont(font)

        # Määritellää painikkeen tyyliasetukset 
        self.TulostapushButton.setStyleSheet(u"background-color: rgb(212, 98, 46);")

        # Asetetaan pääikkunan pääivimpain
        MainWindow.setCentralWidget(self.centralwidget)


        # Määritellään valikko- ja tilarivit 
        self.menubar = QMenuBar(MainWindow)
        self.menubar.setObjectName(u"menubar")

        # Luodaan tyhjä valkkorivi
        self.menubar.setGeometry(QRect(0, 0, 800, 21))
        MainWindow.setMenuBar(self.menubar)

        # Luodaan tilarivi 
        self.statusbar = QStatusBar(MainWindow)
        self.statusbar.setObjectName(u"statusbar")
        MainWindow.setStatusBar(self.statusbar)

        # Kutsutaan metodia, joka muodostaa 8 bittisrt elementtien nimet
        self.retranslateUi(MainWindow)

        # Määritellään signaali, joka annetaan kun tekstikenttää "lineEdit" muokataan
        self.lineEdit.textChanged.connect(self.label.setText)

        QMetaObject.connectSlotsByName(MainWindow)
    
    # Metodi elementtien nimien muuttamiseksi Unicode -> UTF-8 
    def retranslateUi(self, MainWindow):
        MainWindow.setWindowTitle(QCoreApplication.translate("MainWindow", u"MainWindow", None))
        self.pushButton.setText(QCoreApplication.translate("MainWindow", u"PushButton", None))
        self.label.setText(QCoreApplication.translate("MainWindow", u"TextLabel", None))
        self.TulostapushButton.setText(QCoreApplication.translate("MainWindow", u"Tulosta", None))
    #
```
## Koodin suojaaminen ylikirjoittamiselta
Kun käytetään Python-koodiksi käännettyjä `.ui`-tiedostoja vaaran on se, että oma koodi tulee ylikirjoitetuksi aina käyttöliittymää päivitetettäessä. VisualStudio Code -laajennus `Qt for Python` luo aina uuden python-käyttöliittymän, kun `.ui`-tiedosto tallennetaan QtDesignerissa. Tästä syystä oma koodi ja automaattisesti luotu koodi kannattaa eriyttää. Seuraavassa esimerkissä näin on tehty:

```Python
# PYSIDE6-MALLINE SOVELLUKSEN PÄÄIKKUNAN LUOMISEEN
# KÄÄNNETYSTÄ KÄYTTÖLIITTYMÄTIEDOSTOSTA (MainWindow.py)
# =====================================================

# KIRJASTOJEN JA MODUULIEN LATAUKSET
# ----------------------------------
import os # Polkumääritykset
import sys # Käynnistysargumentit

from PySide6 import QtWidgets # Qt-vimpaimet
from mainWindow_ui import Ui_MainWindow # Käännetyn käyttöliittymän luokka

# Määritellään luokka, joka perii QMainWindow- ja Ui_MainWindow-luokan
class MainWindow(QtWidgets.QMainWindow, Ui_MainWindow):
    """A class for creating main window for the application"""
    
    # Määritellään olionmuodostin ja kutsutaan yliluokkien muodostimia
    def __init__(self):
        super().__init__()

        # Luodaan käyttöliittymä konvertoidun tiedoston perusteella MainWindow:n ui-ominaisuudeksi. Tämä suojaa lopun MainWindow-olion ylikirjoitukselta, kun ui-tiedostoa päivitetään
        self.ui = Ui_MainWindow()

        # Kutsutaan käyttöliittymän muodostusmetodia setupUi
        self.ui.setupUi(self)

        # OHJELMOIDUT SIGNAALIT
        # ---------------------
        
        # Kun Tulosta painiketta on klikattu, kutsutaan updatePrintedLabel-metodia
        self.ui.tulostaPushButton.clicked.connect(self.updatePrintedLabel)
   
   
    # OHJELMOIDUT SLOTIT
    # ------------------

    # Muutetaan tulostettuLabel:n sisältö: teksti ja väri
    def updatePrintedLabel(self):
        self.ui.tulostettuLabel.setText('Tulostettu')
        self.ui.tulostettuLabel.setStyleSheet(u"color: rgb(0, 255, 0);")


# Luodaan sovellus
app = QtWidgets.QApplication(sys.argv)

# Luodaan objekti pääikkunalle ja tehdään siitä näkyvä
window = MainWindow()
window.show()

# Käynnistetään sovellus ja tapahtumienkäsittelijä
app.exec()
```

