> Originally written by Matthew Archer (@Fincap) 17/09/2020 on Redmine
### Motivation

The current nature of the MainWindow is that it has a reference to the PatientDictContainer, and then it extracts dozens of variables from the container as instance attributes. Then, all the components of the MainWindow have the MainWindow object itself passed down into these components as instance attributes. Further, instance attributes of these components are extracted from the MainWindow passed down. Further from that, the component classes themselves directly manipulate the MainWindow object.

This is poor adherence to Object-Orient Programming and is a large part of why it is so difficult to fix the memory leak. With a restructure it would be far easier to keep track of references to a single set of data and allow us to massively reduce the size of the memory leak.

### Prototype

The prototype simply creates a new window the replace the main window. All the window contains is the PatientDictContainer as an instance attribute and a button to open a new patient (closing the window and returning to the open patient window). This was tested and the memory was analyzed and it was found that even with this prototype, the dataset was still sitting there. However, a line was added in right as the main window closes to delete the dataset, which freed it from memory. This meant that there was still a memory leak, however each time the patient window was opened it leaked only a few MB compared to the current leak which contained the entire dataset (hundreds of MB). This means that, with the prototype, it could be opened dozens if not hundreds of times before it leaks.

This solution was tried with the main window in the existing version of Onko but it didn't work because there are so many references to different aspects of the datasets, and so many instances of the data being duplicated that deleting just the instance attributes in the mainpage didn't work.

### Restructure

* Turn the PatientDictContainer into a Singleton and allow it to be fed new data as required.
* Remove all instance attributes from MainWindow and its components that merely copy data from the PatientDictContainer and instead have those instance attributes point to data within the container.
* In no instance should any Component of the MainWindow have the MainWindow object as an attribute. Instead, these components should be refactors to be children of the QWidget class. This promotes the OOP practice that any of these components could theoretically be added as widgets into _any_ PyQt program (given that program also has a PatientDictContainer singleton). This also allows for reuse of components within OnkoDICOM itself (which would prove useful in having a DICOMView in both the main page _and_ the ROI Draw window, which would not work as it stands). It is dangerous to let components of the MainWindow modify the MainWindow directly, instead the components should be defined relative to the project's Model, and exist independently of the MainWindow. The MainWindow, then, should be responsible for how these components are organized.

### New Class Diagram

![Imperfect, but effectively demonstrates to outcome desired](https://i.imgur.com/vvIOvfN.png)