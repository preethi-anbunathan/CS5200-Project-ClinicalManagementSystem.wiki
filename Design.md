### **DESIGN DESCRIPTION**
The project revolves around three main users called patients, doctors and pharmacists. Users are related to each other. Admin has access over all the classes and is controller of the system. Doctor can have many patients and patients can take appointment from various doctors, patients can access pharmacist data and give ratings. Pharmacist can accept feedback and rate other users. Domain objects are defined which contain data relating to the need of users such as pharmacy which supplies medicines to pharmacist, pharmacist can order from pharmacy according to the report recommended by doctor. Pharmacy can advertise drugs approved by FDA to all the users.It can also supply material/drugs to laboratory for experiments/diagnostics mentioned by doctor. Doctor can prescribe medicine to patients with the help of diagnostic reports and laboratory reports. Laboratory can access patient samples from patients to perform experiment. Doctors can access lab reports and give out remarks in diagnostic reports. Statistical information about the diagnostic reports are accessed by patients and guardians to choose the doctor accordingly. Patient Guardian is an anonymous user which can access ratings and security metadata to recommend patients. They can also register as users if the patient is below 18 or older than 60. 


### **SEQUENCE DAIGRAM**

![](https://github.com/preethi-anbunathan/cs5200-spring2018-anbunathan/blob/master/Sequence%20Diagram.png)

### **CLASS DIAGRAM**

![](https://github.com/preethi-anbunathan/cs5200-spring2018-project-anbunathan_nagaraj/blob/master/Clinical%20Management%20System-%20Class%20Diagram%20-%20New%20Page%20(1).png)
