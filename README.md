# 11111
task_generator/
├── task_generator.py      # Главный файл приложения
├── tasks_history.json     # Файл с историей (создаётся автоматически)
├── .gitignore
└── README.md

import tkinter as tk
from tkinter import ttk, messagebox
import random
import json
import os
from datetime import datetime

HISTORY_FILE = "tasks_history.json"

# Предопределённые задачи
DEFAULT_TASKS = [
    {"name": "Прочитать статью по программированию", "type": "учёба"},
    {"name": "Сделать зарядку 15 минут", "type": "спорт"},
    {"name": "Написать пост в блог", "type": "работа"},
    {"name": "Выучить 10 новых английских слов", "type": "учёба"},
    {"name": "Пробежка 2 км", "type": "спорт"},
    {"name": "Проверить рабочие задачи на завтра", "type": "работа"},
    {"name": "Посмотреть вебинар", "type": "учёба"},
    {"name": "Сделать растяжку", "type": "спорт"},
    {"name": "Завершить отчёт", "type": "работа"},
    {"name": "Почитать книгу 20 минут", "type": "учёба"},
    {"name": "Выпить стакан воды", "type": "спорт"},
    {"name": "Позвонить клиенту", "type": "работа"},
    {"name": "Решить задачу на LeetCode", "type": "учёба"},
    {"name": "Отжаться 20 раз", "type": "спорт"},
    {"name": "Сделать бэкап файлов", "type": "работа"}
]


class TaskGenerator:
    def __init__(self, root):
        self.root = root
        self.root.title("Random Task Generator - Генератор случайных задач")
        self.root.geometry("800x650")
        self.root.resizable(True, True)

        # Загрузка задач и истории
        self.tasks = self.load_tasks()
        self.history = []
        self.load_history()

        # Создание интерфейса
        self.create_widgets()
        self.update_history_display()

    def load_tasks(self):
        """Загрузка задач из файла или использование стандартных"""
        tasks_file = "tasks.json"
        if os.path.exists(tasks_file):
            try:
                with open(tasks_file, "r", encoding="utf-8") as f:
                    return json.load(f)
            except:
                return DEFAULT_TASKS.copy()
        return DEFAULT_TASKS.copy()

    def save_tasks(self):
        """Сохранение списка задач"""
        with open("tasks.json", "w", encoding="utf-8") as f:
            json.dump(self.tasks, f, ensure_ascii=False, indent=4)

    def create_widgets(self):
        # Главная рамка
        main_frame = ttk.Frame(self.root, padding="10")
        main_frame.pack(fill="both", expand=True)

        # ===== Рамка генерации задачи =====
        generate_frame = ttk.LabelFrame(main_frame, text="Генератор задач", padding="10")
        generate_frame.pack(fill="x", pady=(0, 10))

        # Текущая задача
        ttk.Label(generate_frame, text="Ваша задача на сегодня:", font=("Arial", 10, "bold")).pack(pady=(0, 5))

        self.current_task_var = tk.StringVar(value="Нажмите кнопку для генерации")
        self.task_label = ttk.Label(generate_frame, textvariable=self.current_task_var,
                                    font=("Arial", 11), wraplength=600, justify="center")
        self.task_label.pack(pady=10)

        # Кнопка генерации
        self.generate_btn = ttk.Button(generate_frame, text="🎲 Сгенерировать случайную задачу",
                                       command=self.generate_task, width=30)
        self.generate_btn.pack(pady=5)

        # ===== Рамка фильтрации =====
        filter_frame = ttk.LabelFrame(main_frame, text="Фильтрация задач", padding="10")
        filter_frame.pack(fill="x", pady=(0, 10))

        ttk.Label(filter_frame, text="Фильтр по типу:").pack(side="left", padx=5)

        self.filter_type_var = tk.StringVar(value="все")
        filter_types = ["все", "учёба", "спорт", "работа"]
        self.filter_combo = ttk.Combobox(filter_frame, textvariable=self.filter_type_var,
                                         values=filter_types, width=15, state="readonly")
        self.filter_combo.pack(side="left", padx=5)
        self.filter_combo.bind("<<ComboboxSelected>>", self.apply_filter)

        self.clear_filter_btn = ttk.Button(filter_frame, text="Сбросить фильтр", command=self.clear_filter)
        self.clear_filter_btn.pack(side="left", padx=10)

        # ===== Рамка истории =====
        history_frame = ttk.LabelFrame(main_frame, text="История сгенерированных задач", padding="10")
        history_frame.pack(fill="both", expand=True)

        # Создание списка с прокруткой для истории
        list_frame = ttk.Frame(history_frame)
        list_frame.pack(fill="both", expand=True)

        scrollbar = ttk.Scrollbar(list_frame)
        scrollbar.pack(side="right", fill="y")

        self.history_listbox = tk.Listbox(list_frame, yscrollcommand=scrollbar.set,
                                          font=("Arial", 10), height=12)
        self.history_listbox.pack(side="left", fill="both", expand=True)
        scrollbar.config(command=self.history_listbox.yview)

        # ===== Рамка добавления новых задач =====
        add_frame = ttk.LabelFrame(main_frame, text="Добавить новую задачу", padding="10")
        add_frame.pack(fill="x", pady=(10, 0))

        # Поле ввода названия задачи
        ttk.Label(add_frame, text="Название задачи:").grid(row=0, column=0, padx=5, pady=5, sticky="e")
        self.new_task_entry = ttk.Entry(add_frame, width=40)
        self.new_task_entry.grid(row=0, column=1, padx=5, pady=5, sticky="ew")

        # Выбор типа задачи
        ttk.Label(add_frame, text="Тип задачи:").grid(row=0, column=2, padx=5, pady=5, sticky="e")
        self.new_task_type_var = tk.StringVar(value="учёба")
        type_combo = ttk.Combobox(add_frame, textvariable=self.new_task_type_var,
                                  values=["учёба", "спорт", "работа"], width=12)
        type_combo.grid(row=0, column=3, padx=5, pady=5)

        # Кнопка добавления
        self.add_btn = ttk.Button(add_frame, text="➕ Добавить задачу", command=self.add_task)
        self.add_btn.grid(row=0, column=4, padx=10, pady=5)

        # Кнопка очистки истории
        clear_history_btn = ttk.Button(history_frame, text="🗑 Очистить историю", command=self.clear_history)
        clear_history_btn.pack(pady=(10, 0))

        # Настройка весов для расширения
        add_frame.columnconfigure(1, weight=1)

    def generate_task(self):
        """Генерация случайной задачи с учётом фильтра"""
        # Применяем фильтр к списку доступных задач
        filter_type = self.filter_type_var.get()
        if filter_type == "все":
            available_tasks = self.tasks
        else:
            available_tasks = [task for task in self.tasks if task["type"] == filter_type]

        if not available_tasks:
            messagebox.showwarning("Нет задач",
                                   f"Нет задач типа '{filter_type}'. Добавьте новые задачи или измените фильтр.")
            return

        # Выбираем случайную задачу
        selected_task = random.choice(available_tasks)
        task_name = selected_task["name"]
        task_type = selected_task["type"]

        # Отображаем задачу
        self.current_task_var.set(f"✨ {task_name} ✨")
        self.task_label.config(foreground="green")

        # Добавляем в историю
        self.add_to_history(task_name, task_type)

    def add_to_history(self, task_name, task_type):
        """Добавление задачи в историю"""
        history_entry = {
            "id": len(self.history) + 1,
            "task": task_name,
            "type": task_type,
            "date": datetime.now().strftime("%Y-%m-%d %H:%M:%S")
        }
        self.history.append(history_entry)
        self.save_history()
        self.update_history_display()

    def update_history_display(self):
        """Обновление отображения истории"""
        self.history_listbox.delete(0, tk.END)

        # Применяем фильтр к истории
        filter_type = self.filter_type_var.get()

        for entry in reversed(self.history):  # Показываем последние сверху
            if filter_type == "все" or entry["type"] == filter_type:
                display_text = f"[{entry['date']}] [{entry['type'].upper()}] {entry['task']}"
                self.history_listbox.insert(tk.END, display_text)

    def apply_filter(self, event=None):
        """Применение фильтра к истории"""
        self.update_history_display()

    def clear_filter(self):
        """Сброс фильтра"""
        self.filter_type_var.set("все")
        self.update_history_display()

    def add_task(self):
        """Добавление новой задачи"""
        task_name = self.new_task_entry.get().strip()
        task_type = self.new_task_type_var.get()

        # Проверка: не пустая строка
        if not task_name:
            messagebox.showerror("Ошибка", "Название задачи не может быть пустым!")
            return

        # Проверка: не дубликат
        for task in self.tasks:
            if task["name"].lower() == task_name.lower() and task["type"] == task_type:
                messagebox.showwarning("Предупреждение", "Такая задача уже существует!")
                return

        # Добавляем задачу
        new_task = {"name": task_name, "type": task_type}
        self.tasks.append(new_task)
        self.save_tasks()

        # Очищаем поле ввода
        self.new_task_entry.delete(0, tk.END)

        messagebox.showinfo("Успех", f"Задача '{task_name}' (тип: {task_type}) добавлена!")

    def clear_history(self):
        """Очистка истории"""
        if messagebox.askyesno("Подтверждение", "Вы уверены, что хотите очистить всю историю?"):
            self.history = []
            self.save_history()
            self.update_history_display()
            messagebox.showinfo("Успех", "История очищена!")

    def save_history(self):
        """Сохранение истории в JSON"""
        try:
            with open(HISTORY_FILE, "w", encoding="utf-8") as f:
                json.dump(self.history, f, ensure_ascii=False, indent=4)
        except Exception as e:
            messagebox.showerror("Ошибка", f"Не удалось сохранить историю: {str(e)}")

    def load_history(self):
        """Загрузка истории из JSON"""
        if os.path.exists(HISTORY_FILE):
            try:
                with open(HISTORY_FILE, "r", encoding="utf-8") as f:
                    self.history = json.load(f)
            except (json.JSONDecodeError, FileNotFoundError):
                self.history = []
        else:
            self.history = []


if __name__ == "__main__":
    root = tk.Tk()
    app = TaskGenerator(root)
    root.mainloop()

    # Python
__pycache__/
*.py[cod]
*.so
.Python
*.pyc
*.pyo
*.pyd

# Virtual environments
venv/
env/
ENV/
virtualenv/
.venv

# IDE
.vscode/
.idea/
*.swp
*.swo
*~
.DS_Store

# Project specific
tasks_history.json
tasks.json
*.log

# Windows
Thumbs.db
desktop.ini
ehthumbs.db

# macOS
.DS_Store
.AppleDouble
.LSOverride
._*

# Инициализация репозитория
git init

# Добавление всех файлов
git add .

# Первый коммит
git commit -m "Initial commit: Random Task Generator"

# Добавление удалённого репозитория
git remote add origin https://github.com/yourusername/task-generator.git

# Отправка на GitHub
git push -u origin main

# Просмотр статуса
git status

# Просмотр истории коммитов
git log --oneline
