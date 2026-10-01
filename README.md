# Sql.loan analysis 
Loan Analysis SQL Project

Project objective
Practice SQL analysis on loan applicant data and answer business-style questions about income, defaults, education, credit score, and loan purpose.

Table used
- loan_data

Skills practiced
- CREATE TABLE
- INSERT INTO
- SELECT
- WHERE
- ORDER BY
- GROUP BY
- CASE
- Aggregation functions like COUNT, AVG
- Filtering with BETWEEN and AND

**Schema (MySQL v8)**

    
    
    
    
    -- Loan Analysis SQL Project
    -- schema.sql
    
    CREATE TABLE loan_data (
        person_age INT,
        person_gender VARCHAR(10),
        person_education VARCHAR(50),
        person_income DECIMAL(12,2),
        person_emp_exp INT,
        person_home_ownership VARCHAR(20),
        loan_amnt DECIMAL(12,2),
        loan_intent VARCHAR(30),
        loan_int_rate DECIMAL(5,2),
        loan_percent_income DECIMAL(5,2),
        cb_person_cred_hist_length INT,
        credit_score INT,
        previous_loan_defaults_on_file VARCHAR(3),
        loan_status INT
    );
    
    
    -- insert_data.sql
    
    INSERT INTO loan_data VALUES
    (22, 'female', 'Master', 71948, 0, 'RENT', 35000, 'PERSONAL', 16.02, 0.49, 3, 561, 'No', 1),
    (21, 'female', 'High School', 12282, 0, 'OWN', 1000, 'EDUCATION', 11.14, 0.08, 2, 504, 'Yes', 0),
    (25, 'female', 'High School', 12438, 3, 'MORTGAGE', 5500, 'MEDICAL', 12.87, 0.44, 3, 635, 'No', 1),
    (23, 'female', 'Bachelor', 79753, 0, 'RENT', 35000, 'MEDICAL', 15.23, 0.44, 2, 675, 'No', 1),
    (24, 'male', 'Master', 66135, 1, 'RENT', 35000, 'MEDICAL', 14.27, 0.53, 4, 586, 'No', 1),
    (21, 'female', 'High School', 12951, 0, 'OWN', 2500, 'VENTURE', 7.14, 0.19, 2, 532, 'No', 1),
    (26, 'female', 'Bachelor', 93471, 1, 'RENT', 35000, 'EDUCATION', 12.42, 0.37, 3, 701, 'No', 1),
    (24, 'female', 'High School', 95550, 5, 'RENT', 35000, 'MEDICAL', 11.11, 0.37, 4, 585, 'No', 1),
    (24, 'female', 'Associate', 100684, 3, 'RENT', 35000, 'PERSONAL', 8.90, 0.35, 2, 544, 'No', 1),
    (21, 'female', 'High School', 12739, 0, 'OWN', 1600, 'VENTURE', 14.74, 0.13, 3, 640, 'No', 1),
    (22, 'female', 'High School', 102985, 0, 'RENT', 35000, 'VENTURE', 10.37, 0.34, 4, 621, 'No', 1),
    (23, 'female', 'Master', 600891, 5, 'MORTGAGE', 30000, 'DEBTCONSOLIDATION', 10.65, 0.05, 3, 670, 'Yes', 0),
    (25, 'male', 'Bachelor', 195718, 0, 'RENT', 35000, 'VENTURE', 7.49, 0.18, 4, 684, 'Yes', 0),
    (24, 'female', 'Bachelor', 13866, 0, 'OWN', 1500, 'PERSONAL', 7.29, 0.11, 3, 600, 'Yes', 0),
    (26, 'male', 'Bachelor', 114645, 2, 'RENT', 31050, 'HOMEIMPROVEMENT', 14.17, 0.27, 3, 681, 'No', 1);
    
    

---

**Query #1**

    -- queries.sql
    
    -- 1. Count applicants by gender
    SELECT person_gender, COUNT(*) AS total_applicants
    FROM loan_data
    GROUP BY person_gender;

| person_gender | total_applicants |
| ------------- | ---------------- |
| female        | 12               |
| male          | 3                |

---
**Query #2**

    -- 2. Average income for each education level
    SELECT person_education, AVG(person_income) AS avg_income
    FROM loan_data
    GROUP BY person_education;

| person_education | avg_income    |
| ---------------- | ------------- |
| Master           | 246324.666667 |
| High School      | 41490.833333  |
| Bachelor         | 99490.6       |
| Associate        | 100684.0      |

---
**Query #3**

    -- 3. Female applicants who own a house
    SELECT *
    FROM loan_data
    WHERE person_gender = 'female'
      AND person_home_ownership = 'OWN';

| person_age | person_gender | person_education | person_income | person_emp_exp | person_home_ownership | loan_amnt | loan_intent | loan_int_rate | loan_percent_income | cb_person_cred_hist_length | credit_score | previous_loan_defaults_on_file | loan_status |
| ---------- | ------------- | ---------------- | ------------- | -------------- | --------------------- | --------- | ----------- | ------------- | ------------------- | -------------------------- | ------------ | ------------------------------ | ----------- |
| 21         | female        | High School      | 12282.0       | 0              | OWN                   | 1000.0    | EDUCATION   | 11.14         | 0.08                | 2                          | 504          | Yes                            | 0           |
| 21         | female        | High School      | 12951.0       | 0              | OWN                   | 2500.0    | VENTURE     | 7.14          | 0.19                | 2                          | 532          | No                             | 1           |
| 21         | female        | High School      | 12739.0       | 0              | OWN                   | 1600.0    | VENTURE     | 14.74         | 0.13                | 3                          | 640          | No                             | 1           |
| 24         | female        | Bachelor         | 13866.0       | 0              | OWN                   | 1500.0    | PERSONAL    | 7.29          | 0.11                | 3                          | 600          | Yes                            | 0           |

---
**Query #4**

    -- 4. Applicants aged between 20 and 25
    SELECT *
    FROM loan_data
    WHERE person_age BETWEEN 20 AND 25;

| person_age | person_gender | person_education | person_income | person_emp_exp | person_home_ownership | loan_amnt | loan_intent       | loan_int_rate | loan_percent_income | cb_person_cred_hist_length | credit_score | previous_loan_defaults_on_file | loan_status |
| ---------- | ------------- | ---------------- | ------------- | -------------- | --------------------- | --------- | ----------------- | ------------- | ------------------- | -------------------------- | ------------ | ------------------------------ | ----------- |
| 22         | female        | Master           | 71948.0       | 0              | RENT                  | 35000.0   | PERSONAL          | 16.02         | 0.49                | 3                          | 561          | No                             | 1           |
| 21         | female        | High School      | 12282.0       | 0              | OWN                   | 1000.0    | EDUCATION         | 11.14         | 0.08                | 2                          | 504          | Yes                            | 0           |
| 25         | female        | High School      | 12438.0       | 3              | MORTGAGE              | 5500.0    | MEDICAL           | 12.87         | 0.44                | 3                          | 635          | No                             | 1           |
| 23         | female        | Bachelor         | 79753.0       | 0              | RENT                  | 35000.0   | MEDICAL           | 15.23         | 0.44                | 2                          | 675          | No                             | 1           |
| 24         | male          | Master           | 66135.0       | 1              | RENT                  | 35000.0   | MEDICAL           | 14.27         | 0.53                | 4                          | 586          | No                             | 1           |
| 21         | female        | High School      | 12951.0       | 0              | OWN                   | 2500.0    | VENTURE           | 7.14          | 0.19                | 2                          | 532          | No                             | 1           |
| 24         | female        | High School      | 95550.0       | 5              | RENT                  | 35000.0   | MEDICAL           | 11.11         | 0.37                | 4                          | 585          | No                             | 1           |
| 24         | female        | Associate        | 100684.0      | 3              | RENT                  | 35000.0   | PERSONAL          | 8.9           | 0.35                | 2                          | 544          | No                             | 1           |
| 21         | female        | High School      | 12739.0       | 0              | OWN                   | 1600.0    | VENTURE           | 14.74         | 0.13                | 3                          | 640          | No                             | 1           |
| 22         | female        | High School      | 102985.0      | 0              | RENT                  | 35000.0   | VENTURE           | 10.37         | 0.34                | 4                          | 621          | No                             | 1           |
| 23         | female        | Master           | 600891.0      | 5              | MORTGAGE              | 30000.0   | DEBTCONSOLIDATION | 10.65         | 0.05                | 3                          | 670          | Yes                            | 0           |
| 25         | male          | Bachelor         | 195718.0      | 0              | RENT                  | 35000.0   | VENTURE           | 7.49          | 0.18                | 4                          | 684          | Yes                            | 0           |
| 24         | female        | Bachelor         | 13866.0       | 0              | OWN                   | 1500.0    | PERSONAL          | 7.29          | 0.11                | 3                          | 600          | Yes                            | 0           |

---
**Query #5**

    -- 5. Applicants with income above 100000
    SELECT *
    FROM loan_data
    WHERE person_income > 100000;

| person_age | person_gender | person_education | person_income | person_emp_exp | person_home_ownership | loan_amnt | loan_intent       | loan_int_rate | loan_percent_income | cb_person_cred_hist_length | credit_score | previous_loan_defaults_on_file | loan_status |
| ---------- | ------------- | ---------------- | ------------- | -------------- | --------------------- | --------- | ----------------- | ------------- | ------------------- | -------------------------- | ------------ | ------------------------------ | ----------- |
| 24         | female        | Associate        | 100684.0      | 3              | RENT                  | 35000.0   | PERSONAL          | 8.9           | 0.35                | 2                          | 544          | No                             | 1           |
| 22         | female        | High School      | 102985.0      | 0              | RENT                  | 35000.0   | VENTURE           | 10.37         | 0.34                | 4                          | 621          | No                             | 1           |
| 23         | female        | Master           | 600891.0      | 5              | MORTGAGE              | 30000.0   | DEBTCONSOLIDATION | 10.65         | 0.05                | 3                          | 670          | Yes                            | 0           |
| 25         | male          | Bachelor         | 195718.0      | 0              | RENT                  | 35000.0   | VENTURE           | 7.49          | 0.18                | 4                          | 684          | Yes                            | 0           |
| 26         | male          | Bachelor         | 114645.0      | 2              | RENT                  | 31050.0   | HOMEIMPROVEMENT   | 14.17         | 0.27                | 3                          | 681          | No                             | 1           |

---
**Query #6**

    -- 6. Show average loan amount by loan intent
    SELECT loan_intent, AVG(loan_amnt) AS avg_loan_amount
    FROM loan_data
    GROUP BY loan_intent;

| loan_intent       | avg_loan_amount |
| ----------------- | --------------- |
| PERSONAL          | 23833.333333    |
| EDUCATION         | 18000.0         |
| MEDICAL           | 27625.0         |
| VENTURE           | 18525.0         |
| DEBTCONSOLIDATION | 30000.0         |
| HOMEIMPROVEMENT   | 31050.0         |

---
**Query #7**

    -- 7. Show number of defaults vs non-defaults
    SELECT loan_status, COUNT(*) AS total
    FROM loan_data
    GROUP BY loan_status;

| loan_status | total |
| ----------- | ----- |
| 1           | 11    |
| 0           | 4     |

---
**Query #8**

    -- 8. CASE: classify income level
    SELECT
        person_gender,
        person_income,
        CASE
            WHEN person_income < 50000 THEN 'Low Income'
            WHEN person_income BETWEEN 50000 AND 150000 THEN 'Middle Income'
            ELSE 'High Income'
        END AS income_band
    FROM loan_data;

| person_gender | person_income | income_band   |
| ------------- | ------------- | ------------- |
| female        | 71948.0       | Middle Income |
| female        | 12282.0       | Low Income    |
| female        | 12438.0       | Low Income    |
| female        | 79753.0       | Middle Income |
| male          | 66135.0       | Middle Income |
| female        | 12951.0       | Low Income    |
| female        | 93471.0       | Middle Income |
| female        | 95550.0       | Middle Income |
| female        | 100684.0      | Middle Income |
| female        | 12739.0       | Low Income    |
| female        | 102985.0      | Middle Income |
| female        | 600891.0      | High Income   |
| male          | 195718.0      | High Income   |
| female        | 13866.0       | Low Income    |
| male          | 114645.0      | Middle Income |

---
**Query #9**

    -- 9. Applicants with previous defaults
    SELECT *
    FROM loan_data
    WHERE previous_loan_defaults_on_file = 'Yes';

| person_age | person_gender | person_education | person_income | person_emp_exp | person_home_ownership | loan_amnt | loan_intent       | loan_int_rate | loan_percent_income | cb_person_cred_hist_length | credit_score | previous_loan_defaults_on_file | loan_status |
| ---------- | ------------- | ---------------- | ------------- | -------------- | --------------------- | --------- | ----------------- | ------------- | ------------------- | -------------------------- | ------------ | ------------------------------ | ----------- |
| 21         | female        | High School      | 12282.0       | 0              | OWN                   | 1000.0    | EDUCATION         | 11.14         | 0.08                | 2                          | 504          | Yes                            | 0           |
| 23         | female        | Master           | 600891.0      | 5              | MORTGAGE              | 30000.0   | DEBTCONSOLIDATION | 10.65         | 0.05                | 3                          | 670          | Yes                            | 0           |
| 25         | male          | Bachelor         | 195718.0      | 0              | RENT                  | 35000.0   | VENTURE           | 7.49          | 0.18                | 4                          | 684          | Yes                            | 0           |
| 24         | female        | Bachelor         | 13866.0       | 0              | OWN                   | 1500.0    | PERSONAL          | 7.29          | 0.11                | 3                          | 600          | Yes                            | 0           |

---
**Query #10**

    -- 10. Highest credit score applicant
    SELECT *
    FROM loan_data
    ORDER BY credit_score DESC
    LIMIT 1;

| person_age | person_gender | person_education | person_income | person_emp_exp | person_home_ownership | loan_amnt | loan_intent | loan_int_rate | loan_percent_income | cb_person_cred_hist_length | credit_score | previous_loan_defaults_on_file | loan_status |
| ---------- | ------------- | ---------------- | ------------- | -------------- | --------------------- | --------- | ----------- | ------------- | ------------------- | -------------------------- | ------------ | ------------------------------ | ----------- |
| 26         | female        | Bachelor         | 93471.0       | 1              | RENT                  | 35000.0   | EDUCATION   | 12.42         | 0.37                | 3                          | 701          | No                             | 1           |

---

[View on DB Fiddle](https://www.db-fiddle.com/f/x86eayavTKiNvsCggL4UtU/3133)



Suggested workflow
1. Run schema.sql
2. Run insert_data.sql
3. Run queries.sql one query at a time
4. Add more questions such as:
   - highest loan by education level
   - average credit score by gender
   - applicants with loan_percent_income above 0.40
   - defaulted applicants with low credit score
