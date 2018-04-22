# **PROJECT**

### **PROBLEM STATEMENT**

A clinical management system has large chunks of structured data – patient records, pharmaceutical records, diagnostic reports and laboratory records associated with each other. The lack of an automated system to manage these records reduces the overall efficiency and functioning of the clinical management system. There is a need for automation in the following: manual patient registration and manual template filled by the doctors to assist in the diagnosis process. The proposed automated clinical management system provides a solution to overcome these problems.

### **PROPOSED SOLUTION**

The clinical management system aims at reducing the average time taken to register a patient by automating the current manual patient registration system. It eliminates the current manual template filled by the doctors to assist in the diagnosis process by replacing it with a computerized format. Provides doctors with a streamlined view of medical reports in a digital format by linking the laboratory with the doctors’ computers. Reduces the time spent by a patient at the pharmacy by linking the doctors’ computer with the pharmacy there by eliminating half of the usual process in dispensing medication. It allows for statistical reports on facts such as number of new patients diagnosed and number of fatalities for given period within a short time frame. Provides an alert facility to remind doctors of patients who are visiting the doctor on a follow up of the previous visit. Main objective involves creating a system with a simple interface that needs limited keyboard input from users.

### **DOMAIN OBJECTS**

1.	Pharmacy
2.	Laboratory 
3.	Patient health Diagnostic 

### **USERS** 

1.	Nurse
2.	Patient
3.	Administrator
4.      Flicker API 

### **USE CASES**
### **GOALS ACCOMPLISHED BY USERS**

 
_**Patient**_
1. Patient can request for medicines from the pharmacy.
2. Can view the patient record, diagnostic report and laboratory report.
3. Can fix an appointment with a Doctor.

_**Nurse**_
1. Access the pharmacy records and order from pharmacy.
2. CRUD on patient records
3. View the laboratory reports.
4. View, edit and delete the diagnostic report of a patient.

_**Administrator**_
1. Checks the functionality of the system by monitoring the operations.
2. Has the privilege to access the patient, doctor and pharmacy records.

### **RELATIONS BETWEEN USERS**

**_Doctor -> Pharmacist_**
1. Doctor can request medicines from the pharmacist.
2. Doctor can access pharmacy records.

**_Pharmacist -> Doctor_**
1. Pharmacist can access the patient records owned by the Doctor.
2. Pharmacist updates medicines provided to a patient in the Doctor's records.

**_Patient -> Pharmacist_**
1. Patient can order medicines from the pharmacist.
2. Patient can give feedback on the previous dosage of medicine provided.

**_Pharmacist -> Patient_**
1. Pharmacist provides medicines to patients 
2. Pharmacist can suggest medicines to the patients.

**_Doctor -> Patient_**
1. Doctor can treat a patient.
2. Doctor can suggest another doctor.

**_Patient -> Doctor_**
1. Patient can consult a Doctor.
2. Patient can alert the doctor in case of an emergency.

### **RELATIONS BETWEEN USERS AND DOMAIN OBJECTS**

**_Doctor & Pharmacy_**
1. Doctor can access pharmacy records.
2. Doctor can order from the pharmacy.

**_Doctor & Laboratory_**
1. Doctor can access the laboratory reports.
2. Doctor can request for different/additional reports.

**_Doctor & Patient health Diagnostic_**
1. Doctor can review the diagnostic report.
2. Doctor can provide his diagnosis along with the laboratory reports to the Diagnostic team.

**_Patient & Pharmacy_**
1. Patient can order drugs from the pharmacy.
2. Patient can give feedback of their earlier drug dosage.

**_Patient & Laboratory_**
1. Patient can access the laboratory reports.
2. Patient's samples like blood will be needed by the laboratory.

**_Patient & Patient health Diagnostic_**
1. Patient can access the diagnostic report.
2. Patient can review their own report and rate the clinic based on the fatality rate obtained from the reports of all patients.

**_Pharmacist & Pharmacy_**
1. Pharmacist have access to all pharmacy records.
2. Pharmacist will have the physical conditions and security information regarding drugs (FDA).

**_Pharmacist & Laboratory_**
1. Pharmacist can access the laboratory reports.
2. Pharmacist can supply the required laboratory equipment.

**_Pharmacist & Patient health Diagnostic_**
1. Pharmacist will dispense medicines based on the diagnostic report.
2. Pharmacist sends the patient's medicine list to the diagnostic team.

### **RELATIONS BETWEEN DOMAIN OBJECTS**

**_Laboratory and Pharmacy_**
1. Laboratory equipment can be obtained from the pharmacy.
2. Laboratory reports can be accessed by the pharmacy staffs.
3. Pharmacy medicines can be provided based on the results obtained from the laboratory.

**_Laboratory and Patient Health Diagnostic_**
1. Patient health diagnostic generates reports based on the lab reports obtained from Laboratory.
2. New laboratory reports can be requested for diagnosis.

**_Pharmacy and Patient Health Diagnostic_**
1. Medicines from the pharmacy will be provided based on the report obtained from Diagnostic team.
2. Pharmacy records of a patient will be sent to the Diagnostic team.

### **AKIDO API**

We will be using Akido API for our application of clinical management system. It provides standard API layer around the project and is specifically designed for patient monitoring and healthcare services as it uses not only the basic functionality but also integrates other applications and health record software. Akido provides basic data for healthcare management and patient diagnostic services among others. In our application records contain patients, doctors, pharmacist as main users, hence the need for data will be outsourced to the service through this API. It can outsource to other applications including our needs for pharmacy. It helps managing doctor, patient and pharmacist information.
(https://www.programmableweb.com/api/akido)
