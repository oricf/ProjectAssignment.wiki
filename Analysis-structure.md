For this app we used object-oriented programming. Due to this the files to run this program consist of several different classes and other functions. We also use csv files where all of the patient data is stored. 

We have 9 different classes, those being: azucar, cita, comida, insulina, medicacion, paciente, persona, receta y sintomas. 

Each of these classes is responsible for storing a certain part of the data for the patient where azucar stores the blood sugar levels, cita the appointments, comida the foods that the person has eaten, insulina the amount of insulin the person has injected, medicacion which pills the patient has taken, paciente the information of the patient, persona serves the same purpose as paciente, receta stores a few recipes and sintomas all of the symptoms. 

Aside from these classes we have a main class which is not used to store information, but it is where the graphic design of the app is. This class grafico is in charge of running the program as we see it. 

We then have another clas,s utilidades, which is used to read the csv and it also has the necessary functions to edit these csv from the actual app. 

Finally, we have the class diabetrack which has a series of fundamental functions that are called in the class grafico to assure the program works the way we need it to. 

To actually run the app you need to run the following code:

       def main():
           g=Grafico()
           g.inicio_sesion()

       if __name__=="__main__":
           main()



