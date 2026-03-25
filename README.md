# password_generator_CODESOFT_PYTHON_INTERNSHIP
A Tkinter-based password generator with SQLite integration. Users can generate secure, randomized passwords with uppercase, lowercase, numbers, and symbols, validate inputs, and save credentials to a database via a simple, user-friendly GUI.







import random
import tkinter as tk
from tkinter import *
from tkinter import messagebox
import sqlite3

# Database setup
with sqlite3.connect("users.db") as db:
    cursor = db.cursor()
    cursor.execute("""
        CREATE TABLE IF NOT EXISTS users(
            Username TEXT NOT NULL,
            GeneratedPassword TEXT NOT NULL
        );
    """)
    db.commit()


class GUI:
    def __init__(self, master):
        self.master = master

        # Variables
        self.n_username = StringVar()
        self.n_generatedpassword = StringVar()
        self.n_passwordlen = IntVar()

        master.title("Password Generator")
        master.geometry("600x500")
        master.config(bg='#FF8000')
        master.resizable(False, False)

        Label(text="PASSWORD GENERATOR:", anchor="n",
              fg='darkblue', bg='#FF8000',
              font="arial 20 bold underline").grid(row=0, column=1)

        # Username
        Label(text="Enter User Name:", font="times 15 bold",
              bg="#FF8000", fg="darkblue").grid(row=4, column=0)
        self.textfield = Entry(textvariable=self.n_username,
                               font="times 15", bd=6, relief="ridge")
        self.textfield.grid(row=4, column=1)
        self.textfield.focus_set()

        # Password length
        Label(text="Enter Password Length:", font="times 15 bold",
              bg="#ffb000", fg="darkblue").grid(row=6, column=0)
        self.length_textfield = Entry(textvariable=self.n_passwordlen,
                                      font="times 15", bd=6, relief="ridge")
        self.length_textfield.grid(row=6, column=1)

        # Generated password
        Label(text="Generated Password:", font="times 15 bold",
              bg="#ffb000", fg="darkblue").grid(row=8, column=0)
        self.generated_password_textfield = Entry(
            textvariable=self.n_generatedpassword,
            font="times 15", bd=6, relief="ridge", fg="#0C1D3C")
        self.generated_password_textfield.grid(row=8, column=1)

        # Buttons
        Button(text="GENERATE PASSWORD", bd=3, relief="solid",
               font="Verdana 12 bold", fg="#68228B", bg="#BCE7E8",
               command=self.generate_pass).grid(row=11, column=1)

        Button(text="ACCEPT", bd=3, relief="solid",
               font="Helvetica 12 bold", fg="#458B00", bg="#FFFAF0",
               command=self.accept_fields).grid(row=13, column=1)

        Button(text="RESET", bd=3, relief="solid",
               font="Helvetica 12 bold", fg="#458B00", bg="#FFFAF0",
               command=self.reset_fields).grid(row=15, column=1)

    def generate_pass(self):
        name = self.textfield.get()
        leng = self.length_textfield.get()

        if name == "":
            messagebox.showerror("Error", "Name cannot be empty")
            return
        if not name.isalpha():
            messagebox.showerror("Error", "Name must be a string")
            self.textfield.delete(0, END)
            return
        try:
            length = int(leng)
        except ValueError:
            messagebox.showerror("Error", "Password length must be a number")
            return
        if length < 6:
            messagebox.showerror("Error", "Password must be at least 6 characters long")
            return

        self.generated_password_textfield.delete(0, END)

        upper = list("ABCDEFGHIJKLMNOPQRSTUVWXYZ")
        lower = list("abcdefghijklmnopqrstuvwxyz")
        chars = list("@#$%&()\"?!")
        numbers = list("1234567890")

        # Ensure mix of characters
        u = random.randint(1, length - 3)
        l = random.randint(1, length - 2 - u)
        c = random.randint(1, length - 1 - u - 1)
        n = length - u - l - c

        password = random.sample(upper, u) + random.sample(lower, l) + \
                   random.sample(chars, c) + random.sample(numbers, n)
        random.shuffle(password)
        gen_passwd = "".join(password)
        self.generated_password_textfield.insert(0, gen_passwd)

    def accept_fields(self):
        with sqlite3.connect("users.db") as db:
            cursor = db.cursor()
            cursor.execute("SELECT * FROM users WHERE Username = ?", (self.n_username.get(),))
            if cursor.fetchall():
                messagebox.showerror("Error", "This username already exists! Please use another username")
            else:
                cursor.execute("INSERT INTO users(Username, GeneratedPassword) VALUES(?, ?)",
                               (self.n_username.get(), self.n_generatedpassword.get()))
                db.commit()
                messagebox.showinfo("Success!", "Password saved successfully")

    def reset_fields(self):
        self.textfield.delete(0, END)
        self.length_textfield.delete(0, END)
        self.generated_password_textfield.delete(0, END)


if __name__ == '__main__':
    root = Tk()
    pass_gen = GUI(root)
    root.mainloop()
