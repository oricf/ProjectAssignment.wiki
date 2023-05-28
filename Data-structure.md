In this part of the wiki I will explain three of the main functions used throughout the app. 

First I will begin with the function that we use to read the csv where all of the patient data is stored:

    def csv_sintomas(self):
          temporal={}
          df_lectura_dic = pd.read_csv('Archivos csv/sintomas.csv', sep=',',encoding ='utf-8')
          for linea in df_lectura_dic.itertuples():
              sint=Sintomas(linea.nombre, linea.fecha, linea.estado)
              variable = linea.nombre + linea.fecha
              temporal[variable]=sint
          return temporal

The function creates a dictionary which contains all the information provided in the csv. 



The next function allows for the information that is entered in the app to be added to the corresponding dictionary and to later be added to the csv:


    def anadir_com(self, nombre, hora):
           nombre = str(nombre)
           fecha = str(self.devolver_fecha_hoy())
           hora = str(hora)
           com = Comida(nombre, fecha, hora)
           variable = nombre + fecha + hora
           self.leccomidas[variable]=com
           util = Utilidades()
           lista_nombres = []
           lista_fecha = []
           lista_hora = []
           for elem in self.leccomidas:
               lista_nombres.append(self.leccomidas[elem].nombre)
               lista_fecha.append(self.leccomidas[elem].fecha)
               lista_hora.append(self.leccomidas[elem].hora)
           util.crear_comidas(lista_nombres, lista_fecha, lista_hora)

The last function I want to point out today that I believe is essential to understand the program is one that has to do with the graphic design. It is one of the simple ones but it has the important information included:

     def inicio_sesion(self):
        self.usuariopac = Label(self.principal, text='Usuario:', font=('Courier New', 13))
        self.usuariopac.place(x=30,y=15)
        self.usuario = None
        self.introusuario = Entry(self.principal, width=35)
        self.introusuario.config(bg='#e3d3ed', bd=3)
        self.introusuario.place(x=150,y=15)
        
        self.contrasenapac = Label(self.principal, text='Contrasena:', font=('Courier New', 13))
        self.contrasenapac.place(x=30,y=115)
        self.contrasena = None
        self.introcontrasena = Entry(self.principal, width=35)
        self.introcontrasena.config(bg='#e3d3ed', bd=3)
        self.introcontrasena.place(x=150, y=115)
       
        # Cuando se presiona el boton ejecuta la funcion revisar y dira si es correcta la informacion introducida.
        self.ingresar = Button(self.principal, text='Ingresar', command=self.revisar, font=('Courier New', 13))
        self.ingresar.place(x=150, y=530)

        
        self.principal.mainloop()
This function is used to create the log in page that we see at the very beginning. Showing where each label and button that makes it up goes. 
