# Karatyaev-Ivan
import tkinter as tk
from tkinter import ttk, messagebox
import requests
import json
import os


class CurrencyConverter:
    def __init__(self, root):
        self.root = root
        self.root.title("Currency Converter")
        self.root.geometry("600x500")

        # Загрузка истории
        self.history = self.load_history()

        self.setup_ui()

    def setup_ui(self):
        # Выбор валюты FROM
        tk.Label(self.root, text="Из:").grid(row=0, column=0, padx=10, pady=5, sticky="w")
        self.from_currency = ttk.Combobox(self.root, values=["USD", "EUR", "RUB", "GBP", "JPY"])
        self.from_currency.current(0)
        self.from_currency.grid(row=0, column=1, padx=10, pady=5)

        # Выбор валюты TO
        tk.Label(self.root, text="В:").grid(row=1, column=0, padx=10, pady=5, sticky="w")
        self.to_currency = ttk.Combobox(self.root, values=["USD", "EUR", "RUB", "GBP", "JPY"])
        self.to_currency.current(1)
        self.to_currency.grid(row=1, column=1, padx=10, pady=5)

        # Поле ввода суммы
        tk.Label(self.root, text="Сумма:").grid(row=2, column=0, padx=10, pady=5, sticky="w")
        self.amount_entry = tk.Entry(self.root)
        self.amount_entry.grid(row=2, column=1, padx=10, pady=5)

        # Кнопка конвертации
        convert_btn = tk.Button(self.root, text="Конвертировать", command=self.convert_currency)
        convert_btn.grid(row=3, column=0, columnspan=2, pady=10)

        # Метка результата
        self.result_label = tk.Label(self.root, text="", font=("Arial", 12))
        self.result_label.grid(row=4, column=0, columnspan=2, pady=10)

        # Таблица истории
        tk.Label(self.root, text="История конвертаций:").grid(row=5, column=0, columnspan=2, pady=10)
        columns = ("From", "To", "Amount", "Result")
        self.history_tree = ttk.Treeview(self.root, columns=columns, show="headings", height=8)
        for col in columns:
            self.history_tree.heading(col, text=col)
            self.history_tree.column(col, width=120)
        self.history_tree.grid(row=6, column=0, columnspan=2, padx=10, pady=5)

        # Обновление таблицы истории
        self.update_history_table()

    def get_exchange_rate(self, from_curr, to_curr):
        """Получение курса через API"""
        try:
            # Замените YOUR_API_KEY на ваш реальный ключ
            api_key = "YOUR_API_KEY"
            url = f"https://api.exchangerate-api.com/v4/latest/{from_curr}"
            response = requests.get(url)
            data = response.json()
            return data["rates"][to_curr]
        except Exception as e:
            messagebox.showerror("Ошибка", f"Не удалось получить курс: {e}")
            return None

    def convert_currency(self):
        """Конвертация валюты"""
        try:
            amount = float(self.amount_entry.get())
            if amount <= 0:
                messagebox.showerror("Ошибка", "Сумма должна быть положительным числом")
                return

            from_curr = self.from_currency.get()
            to_curr = self.to_currency.get()

            rate = self.get_exchange_rate(from_curr, to_curr)
            if rate is None:
                return

            result = amount * rate
            result_text = f"{amount} {from_curr} = {result:.2f} {to_curr}"
            self.result_label.config(text=result_text)

            # Добавление в историю
            self.history.append({
                "from": from_curr,
                "to": to_curr,
                "amount": amount,
                "result": round(result, 2)
            })
            self.save_history()
            self.update_history_table()
        except ValueError:
            messagebox.showerror("Ошибка", "Введите корректное число")

    def save_history(self):
        """Сохранение истории в JSON"""
        with open("history.json", "w", encoding="utf-8") as f:
            json.dump(self.history, f, indent=2, ensure_ascii=False)

    def load_history(self):
        """Загрузка истории из JSON"""
        if os.path.exists("history.json"):
            with open("history.json", "r", encoding="utf-8") as f:
                return json.load(f)
        return []

    def update_history_table(self):
        """Обновление таблицы истории"""
        for item in self.history_tree.get_children():
            self.history_tree.delete(item)
        for record in self.history:
            self.history_tree.insert("", "end", values=(
                record["from"],
                record["to"],
                record["amount"],
                record["result"]
            ))

if __name__ == "__main__":
    root = tk.Tk()
    app = CurrencyConverter(root)
    root.mainloop()
