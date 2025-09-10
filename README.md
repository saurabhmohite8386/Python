import tkinter as tk
from tkinter import messagebox
import requests
import json

# -------------------------------
# Mock CPI Endpoint (replace with your actual iFlow endpoint)
# -------------------------------
CPI_ENDPOINT = "https://<your-cpi-tenant>/http/fetchQuiz"
CPI_USERNAME = "your_username"
CPI_PASSWORD = "your_password"

# For demo purposes, let's use a sample quiz JSON (mock response)
SAMPLE_QUIZ = {
    "quizId": "101",
    "questions": [
        {
            "question": "What is the capital of India?",
            "options": ["Mumbai", "Delhi", "Kolkata", "Chennai"],
            "answer": "Delhi"
        },
        {
            "question": "2 + 2 = ?",
            "options": ["3", "4", "5", "6"],
            "answer": "4"
        }
    ]
}


class QuizApp:
    def __init__(self, root):
        self.root = root
        self.root.title("Student Login")
        self.root.geometry("400x300")

        # Hardcoded credentials
        self.username = "student"
        self.password = "1234"

        # Login UI
        self.lbl_user = tk.Label(root, text="Username:")
        self.lbl_user.pack(pady=5)
        self.entry_user = tk.Entry(root)
        self.entry_user.pack(pady=5)

        self.lbl_pass = tk.Label(root, text="Password:")
        self.lbl_pass.pack(pady=5)
        self.entry_pass = tk.Entry(root, show="*")
        self.entry_pass.pack(pady=5)

        self.btn_login = tk.Button(root, text="Login", command=self.login)
        self.btn_login.pack(pady=10)

    def login(self):
        user = self.entry_user.get()
        pwd = self.entry_pass.get()

        if user == self.username and pwd == self.password:
            messagebox.showinfo("Login Success", "Welcome, Student!")
            self.show_dashboard()
        else:
            messagebox.showerror("Login Failed", "Invalid credentials")

    def show_dashboard(self):
        # Clear login screen
        for widget in self.root.winfo_children():
            widget.destroy()

        self.root.title("Student Dashboard")

        lbl = tk.Label(self.root, text="Welcome! You can now take the quiz.", font=("Arial", 12))
        lbl.pack(pady=20)

        btn_test = tk.Button(self.root, text="Take Test", command=self.fetch_quiz)
        btn_test.pack(pady=20)

    def fetch_quiz(self):
        try:
            # In real scenario: Call CPI Data Store iFlow
            # response = requests.get(CPI_ENDPOINT, auth=(CPI_USERNAME, CPI_PASSWORD))
            # quiz_data = response.json()
            
            quiz_data = SAMPLE_QUIZ  # using mock JSON
            self.start_quiz(quiz_data)

        except Exception as e:
            messagebox.showerror("Error", f"Failed to fetch quiz: {e}")

    def start_quiz(self, quiz_data):
        self.quiz = quiz_data["questions"]
        self.current_q = 0
        self.score = 0

        # Clear dashboard
        for widget in self.root.winfo_children():
            widget.destroy()

        self.root.title("Quiz")
        self.question_label = tk.Label(self.root, text="", font=("Arial", 12), wraplength=350)
        self.question_label.pack(pady=20)

        self.var_option = tk.StringVar()
        self.radio_buttons = []
        for i in range(4):
            rb = tk.Radiobutton(self.root, text="", variable=self.var_option, value="", font=("Arial", 10))
            rb.pack(anchor="w", padx=50)
            self.radio_buttons.append(rb)

        self.btn_next = tk.Button(self.root, text="Next", command=self.next_question)
        self.btn_next.pack(pady=20)

        self.load_question()

    def load_question(self):
        q = self.quiz[self.current_q]
        self.question_label.config(text=q["question"])
        self.var_option.set(None)  # reset selection
        for i, option in enumerate(q["options"]):
            self.radio_buttons[i].config(text=option, value=option)

    def next_question(self):
        selected = self.var_option.get()
        if not selected:
            messagebox.showwarning("Warning", "Please select an option!")
            return

        # Check answer
        if selected == self.quiz[self.current_q]["answer"]:
            self.score += 1

        self.current_q += 1
        if self.current_q < len(self.quiz):
            self.load_question()
        else:
            self.show_result()

    def show_result(self):
        for widget in self.root.winfo_children():
            widget.destroy()

        result_text = f"Quiz Completed!\nYour Score: {self.score}/{len(self.quiz)}"
        lbl_result = tk.Label(self.root, text=result_text, font=("Arial", 14))
        lbl_result.pack(pady=50)

        btn_exit = tk.Button(self.root, text="Exit", command=self.root.quit)
        btn_exit.pack(pady=20)


# Run the app
if __name__ == "__main__":
    root = tk.Tk()
    app = QuizApp(root)
    root.mainloop()
