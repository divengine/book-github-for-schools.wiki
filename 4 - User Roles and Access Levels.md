In GitHub, every person who participates in your school’s digital organization needs an account.  
Each person is called a **user**, and each user can be part of the **organization** (your school).

Understanding who can see or edit what is essential for safety, privacy, and good teamwork.

---

### 🧑‍🏫 Common roles in a school setup

| Role        | Description                                  | Typical access                                 |
|-------------|----------------------------------------------|------------------------------------------------|
| **Student** | Learner in the school                        | Own repo only                                  |
| **Teacher** | Educator or subject coordinator              | Own repo + subjects they teach                 |
| **Admin**   | Principal or technical coordinator           | All repos, all projects                        |
| **Parent**  | Optional observer for specific students      | Read-only access to child’s repo (if added)    |

Each user must be added to the school’s GitHub **organization** and assigned permissions carefully.

---

### 🔒 Repository visibility by default

| Repository         | Visibility | Access                                             |
|--------------------|------------|----------------------------------------------------|
| `teacher-ana`      | Private    | Ana + Admin                                        |
| `student-maria`    | Private    | Maria + her teacher(s) + Admin (+ optional parent) |
| `grade5-math`      | Private    | Teachers of the subject                            |
| `school-handbook`  | Public     | Anyone                                             |
| `school-calendar`  | Public or private | Depends on policy                          |

Use **private** by default unless the content is meant for the whole community.

---

### 🛠️ Adjusting access over time

- If a student changes class → change the teacher's access
- If a teacher leaves the school → remove them from the org
- If a parent no longer needs access → remove as collaborator
- If a student graduates → archive the repo or transfer it to their own GitHub account

---

### ✅ Tips

- Use Teams inside the GitHub org to group teachers or subject departments
- Use a naming rule for user accounts if possible (e.g. firstname-lastname)
- Have at least one Admin with full control at all times

---

### 🧠 Why this matters

Access rules protect student privacy and make sure that everyone sees only what they need to.

This builds trust and keeps the system simple and safe.
