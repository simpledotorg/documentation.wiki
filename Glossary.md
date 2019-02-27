| Term                      | Description                                                     |
| -----------               | ----------------------------------------------------------------|
| **Admin**                 | Role with access to the back-end dashboard <br> _Roles:_ <br> - Owner: Tech team; can invite Admins, create facilities <br> - Organization Owner: Has Owner privileges for an Organization excluding Counsellor view <br> - Supervisor: CVHO / STS (registration approvals, etc.) <br> - Analyst: Supervisor with read-only access <br> - Counsellor: Call center employee or equivalent who will follow up with the patient; can view and update Overdue and 48 Hour tabs
| **Blood Pressure (BP)**   | Combination of Systolic and Diastolic BP readings in mm Hg <br> Recorded as Systolic/Diastolic Ex. 120/80
| **BP medicines**          | Name(s) and dosage(s) of medication currently prescribed to a patient
| **BP passport**           | Physical ID provided to the patient
| **BP passport code**      | UUID printed on BP passport, which can be scanned to find the patient
| **BP passport short code**| Physical ID provided to the patient, using which the User can easily identify the patient
| **Business ID**           | IDs other than BP passport that may be associated with a patient (such as Driving License, State Health ID etc.)
| **Call list**             | Used interchangeably with overdue list
| **Clinic**                | Used interchangeably with Facility      
| **Facility**              | Sub-centre <br> PHC (Primary Health Centre) <br> CHC (Community Health Centre) <br> District Hospital (or) <br> Any Public or Private Healthcare Facility <br> All Facilities are identified by a Facility ID <br> Nurse can be linked to one or more Facilities
| **Facility group**        | Group of one or more facilities <br> Users within a facility group sync patient data amongst themselves <br> Users outside a facility group do not sync data amongst themselves
| **Follow up list**        | List of all patients who have missed their appointment (including ones without a phone number) <br> Displayed on the web dashboard
| **ICMR**                  | [Indian Council of Medical Research](https://en.wikipedia.org/wiki/Indian_Council_of_Medical_Research)
| **IHMI**                  | [Indian Hypertension Management Initiative](https://www.resolvetosavelives.org/blog-list/2017/12/4/new-hypertension-initiative-launches-in-india) 
| **Overdue list**          | List of patients who have a phone number and who have missed their appointment <br> Displayed on the nurses' phone
| **Organization**          | One or more facility groups that are part of a single administrative unit
| **Nurse**                 | Primary user of Simple.org app <br> Other users of app may be doctors, and other healthcare professionals
| **Protocol**              | Name(s) and dosage(s) of medication recommended to be prescribed to a patient based on their current BP and BP history <br> Protocols are recommended by the World Health Organisation (WHO)
| **Patient log**           | List of all patients with a BP recorded in that facility <br> Displayed on the nurses' phones
| **Security PIN**          | 4 digit PIN used by the Nurse to login to the app <br> Created by Admin and shared with the Nurse
| **User**                  | User of Simple.org app <br> May be nurses, doctors, or other healthcare professionals