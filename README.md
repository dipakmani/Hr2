#!/usr/bin/env python3
"""
generate_hr_500k_flat.py

Generates a single flat HR CSV with 500,000 rows and many HR-related columns.
Standard library only. No external dependencies.
"""

import csv
import random
import datetime as dt
import os
from math import ceil

# ---------- CONFIG ----------
TOTAL_ROWS = 500_000
NUM_EMPLOYEES = 8000        # unique employees (managers come from same pool)
CHUNK_SIZE = 50_000
OUTPUT_CSV = "hr_flat_500k.csv"
SEED = 42                   # for reproducible randomness (change to None for non-deterministic)
# ----------------------------

if SEED is not None:
    random.seed(SEED)

# Date helpers
TODAY = dt.date.today()
def random_date(start_year=1970, end_year=2002):
    y = random.randint(start_year, end_year)
    m = random.randint(1, 12)
    d = random.randint(1, 28)
    return dt.date(y, m, d)

def random_date_between(start_date, end_date):
    start_ord = start_date.toordinal()
    end_ord = end_date.toordinal()
    return dt.date.fromordinal(random.randint(start_ord, end_ord))

def iso(d):
    return d.isoformat() if isinstance(d, dt.date) else str(d)

# Pools for domain values
FIRST_NAMES = ["Alex","Sam","Jordan","Taylor","Chris","Pat","Jamie","Morgan","Casey","Riley",
               "Amit","Sneha","Priya","Rohan","Anjali","Deepak","Pallavi","Vikram","Neha","Karan"]
LAST_NAMES = ["Sharma","Patel","Kumar","Singh","Iyer","Reddy","Khan","Gupta","Joshi","Mehta",
              "Smith","Johnson","Williams","Brown","Jones","Miller","Davis","Wilson","Moore","Taylor"]
GENDERS = ["Male","Female","Other"]
DEPARTMENTS = ["HR","Finance","Engineering","Sales","Marketing","Operations","Legal","IT","Support","R&D"]
JOB_TITLES = [
    "Software Engineer","Senior Software Engineer","Lead Engineer","Manager","Senior Manager","Director",
    "HR Executive","HR Manager","Finance Executive","Finance Manager","Sales Executive","Sales Manager",
    "Marketing Executive","Operations Manager","Support Engineer","Product Manager","Data Analyst",
    "DevOps Engineer","QA Engineer","Business Analyst"
]
EMPLOYMENT_STATUS = ["Active","On Leave","Resigned","Terminated","Retired","Probation"]
LOCATIONS = ["Pune","Mumbai","Bengaluru","Chennai","Delhi","Hyderabad","Kolkata","Jaipur","Ahmedabad","Noida"]
EDUCATION_LEVELS = ["High School","Diploma","Bachelors","Masters","MBA","PhD","Certification"]
MARITAL = ["Single","Married","Divorced","Widowed"]
NATIONALITIES = ["India","United States","United Kingdom","Canada","Australia","Germany","France","Brazil","Japan","South Africa"]
CERT_NAMES = ["PMP","AWS Certified","Azure Certified","Scrum Master","Six Sigma","Data Science Certification","CFA","SHRM"]
EMPLOYMENT_TYPES = ["Full-Time","Part-Time","Contractor","Intern"]
PAYMENT_PREFERENCES = ["Bank Transfer","Check","Cash"]
SKILL_CATEGORIES = ["Technical","Managerial","Communication","Analytical","Leadership","Domain"]
REVIEW_TYPES = ["Annual","Monthly","Quarterly","Probation","Ad-hoc"]
REVIEW_STATUS = ["Draft","Submitted","Approved","Rejected"]
FEEDBACK_TYPES = ["Positive","Negative","Neutral","Constructive"]
TRAINING_PROGRAMS = ["Onboarding","Leadership","Technical Bootcamp","Soft Skills","Compliance","Manager Training"]
CERT_PROVIDERS = ["Coursera","edX","Udemy","ProviderX","InstituteA","InstituteB"]
CERT_LEVELS = ["Foundation","Associate","Professional","Expert"]
YES_NO = ["Yes","No"]
PREFERENCE = ["Hybrid","WFH","Onsite"]
MENTAL_SUPPORT = ["Used","Not Used","Requested"]
CULTURAL_FIT = ["High","Medium","Low"]
COMPLIANCE = ["Compliant","Violation","Under Review"]

# Build employee masters
def build_employee_master(eid):
    # Some employees hire earlier/late, random DOB/hire date
    dob = random_date(1960, 2000)
    hire_date = random_date_between(dob + dt.timedelta(days=18*365), TODAY)
    fname = random.choice(FIRST_NAMES)
    lname = random.choice(LAST_NAMES)
    gender = random.choice(GENDERS)
    dept = random.choice(DEPARTMENTS)
    title = random.choice(JOB_TITLES)
    status = random.choice(EMPLOYMENT_STATUS)
    location = random.choice(LOCATIONS)
    edu = random.choice(EDUCATION_LEVELS)
    marital = random.choice(MARITAL)
    nationality = random.choice(NATIONALITIES)
    base_salary = random.randint(20000, 300000)  # monthly or yearly depending on locale; random
    return {
        "EmployeeID": f"E{eid:06d}",
        "FirstName": fname,
        "LastName": lname,
        "Gender": gender,
        "DateOfBirth": iso(dob),
        "DateOfHire": iso(hire_date),
        "Department": dept,
        "JobTitle": title,
        "EmploymentStatus": status,
        "Location": location,
        "EducationLevel": edu,
        "MaritalStatus": marital,
        "Nationality": nationality,
        "BaseSalary": base_salary
    }

EMPLOYEES = {i: build_employee_master(i) for i in range(1, NUM_EMPLOYEES+1)}

# Assign managers: choose ~10% as managers that are referenced more often, but every manager is in employee pool
manager_ids = random.sample(list(EMPLOYEES.keys()), k=max(50, NUM_EMPLOYEES // 10))
# For each employee pick a manager (not self), more likely picked managers appear more
def choose_manager_for(eid):
    # bias to pick from manager_ids 80% of time, else any other employee
    if random.random() < 0.8:
        mgr = random.choice(manager_ids)
        if mgr == eid:
            # pick different
            mgr = random.choice([m for m in manager_ids if m != eid])
        return f"E{mgr:06d}"
    else:
        # pick a random employee
        m = random.randint(1, NUM_EMPLOYEES)
        if m == eid:
            m = 1 if eid != 1 else 2
        return f"E{m:06d}"

# Column list: cleaned & normalized from user's supplied fields (flat single table)
COLUMNS = [
    "EmployeeID","FirstName","LastName","Gender","DateOfBirth","DateOfHire","Department","JobTitle","EmploymentStatus",
    "Location","EducationLevel","MaritalStatus","Nationality","CertificationName","EmploymentType","BaseSalary","Bonus",
    "TenureMonth","CertificationID","CertificationDate","CertificationStatus","TrainingProgram","TrainingHours","TrainingScore",
    "SkillCategory","ReviewerRole","SkillAssessmentScore","LearningPath","CertificationProvider","CertificationLevel","TrainingFeedbackScore",
    "RenewalRequired","RenewalDueDate","ReviewPeriod","PromotionEligibility","ReviewType","ReviewStatus","ReviewLocation","PerformanceScore",
    "CompetencyCategory","GoalCategory","FeedbackType","TrainingRecommendation","HireDate","TerminationDate","LastPromotionDate",
    "GoalAchievementPercent","ReviewApproveDate","ReviewSubmissionDate","ReviewerName","StressLevelScore","ImprovementPlan",
    "TrainingHoursTotal","PromotionCount","TeamSize","WorkFromHomeDays","RetentionScore","EngagementScore","InternalPromotion",
    "ParticipationInInitiatives","Performance","Preference","MentalHealthSupportUsage","CulturalFit","TeamDynamics","FeedbackSummary",
    "AbsenceDays","WorkStyle","EngagementLevel","InternalTransferStatus","Mobility","Workplace","SupportLevel","PolicyViolations",
    "ComplianceStatus","TrainingStatus","CareerPath","ManagerID"
]

# Utility to generate a single row for a given employee number
def generate_row(e_num):
    em = EMPLOYEES[e_num]
    # dynamic / per-row random values
    bonus = round(random.uniform(0, em["BaseSalary"] * 0.5), 2)
    # Tenure months = months between hire date and today roughly
    hire_date = dt.date.fromisoformat(em["DateOfHire"])
    tenure_month = max(0, (TODAY.year - hire_date.year) * 12 + (TODAY.month - hire_date.month))
    tenure_month += random.choice([-3,-1,0,0,1,2])  # some variation
    cert_id = f"CERT{random.randint(1,20000):06d}"
    cert_date = random_date(2015, 2025)
    cert_status = random.choice(["Active","Expired","Revoked","In Progress"])
    training_program = random.choice(TRAINING_PROGRAMS)
    training_hours = random.randint(0,40)
    training_score = round(random.uniform(40,100),2)
    skill_category = random.choice(SKILL_CATEGORIES)
    reviewer_role = random.choice(["Peer","Manager","HR","External"])
    skill_assessment = round(random.uniform(1,5),2)
    learning_path = random.choice(["Technical Path","Leadership Path","Generalist Path","Specialist Path"])
    cert_provider = random.choice(CERT_PROVIDERS)
    cert_level = random.choice(CERT_LEVELS)
    training_feedback = round(random.uniform(1,5),2)
    renewal_required = random.choice(YES_NO)
    renewal_due = random_date_between(dt.date.today(), dt.date.today() + dt.timedelta(days=365))
    review_period = f"{random.randint(2018,2025)}-Q{random.randint(1,4)}"
    promotion_elig = random.choice(["Yes","No"])
    review_type = random.choice(REVIEW_TYPES)
    review_status = random.choice(REVIEW_STATUS)
    review_location = random.choice(LOCATIONS)
    performance_score = round(random.uniform(1,5),2)
    competency = random.choice(SKILL_CATEGORIES)
    goal_cat = random.choice(["Revenue","Cost","Quality","Customer","Innovation"])
    feedback_type = random.choice(FEEDBACK_TYPES)
    training_reco = random.choice(TRAINING_PROGRAMS)
    termination_date = "" if random.random() < 0.95 else iso(random_date_between(dt.date.fromordinal(20000), TODAY))
    last_promo = "" if random.random() < 0.8 else iso(random_date_between(dt.date.fromordinal(20000), TODAY))
    goal_achieve = round(random.uniform(0,150),2)
    review_approve = iso(random_date_between(dt.date(2020,1,1), TODAY))
    review_submit = iso(random_date_between(dt.date(2020,1,1), TODAY))
    reviewer_name = random.choice(FIRST_NAMES) + " " + random.choice(LAST_NAMES)
    stress_score = round(random.uniform(1,10),2)
    improvement_plan = random.choice(["Yes","No"])
    training_hours_total = training_hours + random.randint(0,200)
    promotion_count = random.randint(0,5)
    team_size = random.randint(0,200)
    wfh_days = random.randint(0,5)
    retention_score = round(random.uniform(0,100),2)
    engagement_score = round(random.uniform(0,100),2)
    internal_promotion = random.choice(YES_NO)
    participation = random.randint(0,20)
    performance_label = random.choice(["Excellent","Good","Average","Poor"])
    preference = random.choice(PREFERENCE)
    mental_support = random.choice(MENTAL_SUPPORT)
    cultural_fit = random.choice(CULTURAL_FIT)
    team_dyn = random.choice(["Strong","Average","Weak"])
    feedback_summary = random.choice(["Positive","Neutral","Needs Improvement"])
    absence_days = random.randint(0,40)
    work_style = random.choice(["Collaborative","Independent","Flexible","Structured"])
    engagement_level = random.choice(["High","Medium","Low"])
    internal_transfer = random.choice(["Eligible","Not Eligible","Pending"])
    mobility = random.choice(["High","Medium","Low"])
    workplace = random.choice(["Onsite","Remote","Hybrid"])
    support_level = random.choice(["High","Medium","Low"])
    policy_violations = random.randint(0,3)
    compliance_status = random.choice(COMPLIANCE)
    training_status = random.choice(["Completed","In Progress","Not Started"])
    career_path = random.choice(["Individual Contributor","People Manager","Technical Specialist","Executive"])
    manager_id = choose_manager_for(e_num)

    row = [
        em["EmployeeID"], em["FirstName"], em["LastName"], em["Gender"], em["DateOfBirth"], em["DateOfHire"],
        em["Department"], em["JobTitle"], em["EmploymentStatus"], em["Location"], em["EducationLevel"],
        em["MaritalStatus"], em["Nationality"], random.choice(CERT_NAMES), random.choice(EMPLOYMENT_TYPES),
        em["BaseSalary"], bonus, tenure_month, cert_id, iso(cert_date), cert_status,
        training_program, training_hours, training_score, skill_category, reviewer_role, skill_assessment,
        learning_path, cert_provider, cert_level, training_feedback, renewal_required, iso(renewal_due),
        review_period, promotion_elig, review_type, review_status, review_location, performance_score,
        competency, goal_cat, feedback_type, training_reco, em["DateOfHire"], termination_date, last_promo,
        goal_achieve, review_approve, review_submit, reviewer_name, stress_score, improvement_plan,
        training_hours_total, promotion_count, team_size, wfh_days, retention_score, engagement_score,
        internal_promotion, participation, performance_label, preference, mental_support, cultural_fit,
        team_dyn, feedback_summary, absence_days, work_style, engagement_level, internal_transfer, mobility,
        workplace, support_level, policy_violations, compliance_status, training_status, career_path, manager_id
    ]
    return row

# Write CSV in chunks
def generate_csv():
    if os.path.exists(OUTPUT_CSV):
        os.remove(OUTPUT_CSV)
    chunks = ceil(TOTAL_ROWS / CHUNK_SIZE)
    written = 0
    rownum = 0
    with open(OUTPUT_CSV, "w", newline="", encoding="utf-8") as f:
        writer = csv.writer(f)
        writer.writerow(COLUMNS)
        for c in range(chunks):
            batch = []
            start_idx = c * CHUNK_SIZE
            end_idx = min(TOTAL_ROWS, (c+1)*CHUNK_SIZE)
            for i in range(start_idx, end_idx):
                # pick an employee randomly to create a new snapshot/record of
                e_num = random.randint(1, NUM_EMPLOYEES)
                batch.append(generate_row(e_num))
                rownum += 1
            writer.writerows(batch)
            written += len(batch)
            print(f"Chunk {c+1}/{chunks} written. Total rows so far: {written}")
    print(f"Done. File: {OUTPUT_CSV}  Rows: {rownum}")

if __name__ == "__main__":
    generate_csv()
