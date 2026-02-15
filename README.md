Mini Rule-Based Knowledge Based System (Forward Chaining)

1. Project Title: Campus Access & Safety Rule-Based KBS

2. Description: This project implements a simple forward-chaining Knowledge-Based System (KBS) that determines whether a student is granted campus entry based on safety and academic verification rules.
The system: 1) Stores facts 2) Applies IF–THEN rules 3) Infers new facts 4) Produces a final campus entry decision

3. How to Run
a) Open kbs_quiz.ipynb
b) Click Run All Cells
c) Observe inferred facts and final decision output

4. Facts Used
Initial facts: 1) has_valid_id 2) registered_for_semester 3) fees_cleared 4) wearing_mask 5) no_disciplinary_case

5. Rules (IF–THEN Form)
a) IF has_valid_id THEN identity_confirmed
b) IF no_disciplinary_case THEN student_in_good_standing
c) IF identity_confirmed AND registered_for_semester THEN academic_verified
d) IF academic_verified AND fees_cleared THEN access_approved
e) IF access_approved AND wearing_mask AND student_in_good_standing THEN campus_entry_granted
f) IF academic_verified AND NOT wearing_mask THEN safety_violation

6. Final Decision Logic
If the fact "campus_entry_granted" exists in the knowledge base, the system outputs:
FINAL DECISION: ENTRY GRANTED

Otherwise:
FINAL DECISION: ENTRY DENIED

7. Student Details
(Name: Shawn Kangethe Njoroge)
(Student ID: 668730)
