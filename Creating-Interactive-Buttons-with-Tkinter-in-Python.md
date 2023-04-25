Tkinter is a powerful Python module for creating graphical user interfaces (GUIs). It includes a wide range of widgets such as buttons, labels, frames, and more that can be used to create interactive applications. In this tutorial, we will explore how to create interactive buttons using Tkinter.

To begin, make sure to import necessary modules and packages:
import tkinter as tk
from tkinter import messagebox
from PIL import Image, ImageTk

Now, let's create a function called on_button_click that will be called when a button is clicked. In this example, the function will display a map and create a new frame for radio buttons:

***

def on_button_click(self):  
        
        # Show the map in the container frame
        self.map1_canvas = tk.Canvas(self.container, width=500, height=300)
        self.map1_canvas.grid(row=0, column=0, padx=0, pady=0)

        # Hide the initial label and button
        self.label.grid_forget()
        self.button.grid_forget()

        # Create a new frame for radio buttons
        self.radio_frame = tk.Frame(self.master,bg = "#fff0f5")
        self.radio_frame.grid(row=3, column=0, padx=10, pady=10)

        # Add the section selection label and radio buttons

        self.section_label = tk.Label(self.master, text="Please select your current section:", bg = "#fff0f5", font=("Arial", 12, "bold"))
        self.section_label.grid(row=2, column=0, padx=5, pady=5, columnspan=1)
        self.section_label.columnconfigure(0, minsize = 0)

        self.selected_section = tk.StringVar(value="None")
        self.selected_section_list = []

        self.cashier_radio = tk.Radiobutton(self.radio_frame, text="Cashier", variable=self.selected_section, value="Cashier", bg="#fff0f5")
        self.cashier_radio.grid(row=3, column=0, padx=(0,0), pady=0, sticky="w")

        self.starbucks_radio = tk.Radiobutton(self.radio_frame, text="Starbucks", variable=self.selected_section, value="Starbucks", bg="#fff0f5")
        self.starbucks_radio.grid(row=4, column=0, padx=0, pady=0, sticky="w")

        self.hats_radio = tk.Radiobutton(self.radio_frame, text="Hats", variable=self.selected_section, value="Hats", bg="#fff0f5")
        self.hats_radio.grid(row=5, column=0, padx=0, pady=0, sticky="w")

        self.mens_radio = tk.Radiobutton(self.radio_frame, text="Men's Clothing", variable=self.selected_section, value="Men's Clothing", bg="#fff0f5")
        self.mens_radio.grid(row=6, column=0, padx=0, pady=0, sticky="w")

        self.womens_radio = tk.Radiobutton(self.radio_frame, text="Women's Clothing", variable=self.selected_section, value="Women's Clothing", bg="#fff0f5")
        self.womens_radio.grid(row=7, column=0, padx=0, pady=0, sticky="w")

        self.fan_gear_radio = tk.Radiobutton(self.radio_frame, text="Fan Gear", variable=self.selected_section, value="Fan Gear", bg="#fff0f5")
        self.fan_gear_radio.grid(row=3, column=1, padx=0, pady=0, sticky="w")

        self.electronics_radio = tk.Radiobutton(self.radio_frame, text="Electronics", variable=self.selected_section, value="Electronics", bg="#fff0f5")
        self.electronics_radio.grid(row=4, column=1, padx=0, pady=0, sticky="w")

        self.supplies_radio = tk.Radiobutton(self.radio_frame, text="Supplies", variable=self.selected_section, value="Supplies", bg="#fff0f5")
        self.supplies_radio.grid(row=5, column=1, padx=0, pady=0, sticky="w")

        self.books_radio = tk.Radiobutton(self.radio_frame, text="Books", variable=self.selected_section, value="Books", bg="#fff0f5")
        self.books_radio.grid(row=6, column=1, padx=0, pady=0, sticky="w")

        self.clerk_radio = tk.Radiobutton(self.radio_frame, text="Clerk", variable=self.selected_section, value="Clerk", bg="#fff0f5")
        self.clerk_radio.grid(row=7, column=1, padx=0, pady=0, sticky="w")

        self.textbooks_radio = tk.Radiobutton(self.radio_frame, text="Textbooks", variable=self.selected_section, value="Textbooks", bg="#fff0f5")
        self.textbooks_radio.grid(row=8, column=1, padx=0, pady=0, sticky="w")

        # Add the section selection submit button
        self.section_submit_button = tk.Button(self.master, bg="#d0f0c0", fg="black", font=("Arial", 10, "bold"), bd=3, relief="raised", width=5, height=1, text="Next", command=self.on_section_submit, anchor="center")
        self.section_submit_button.grid(row=9, column=0, padx=10, pady=10, columnspan=2)

Then, we create a function for the section selection submit button to move to the next page. This function also creates the "new page" by deleting all the buttons from the previous section and adds in checkboxes for the user to select:

***

def on_section_submit(self):
        # Get the selected section
        selected_section = self.selected_section.get()

        # If no section is selected, show an error message
        if selected_section == "None":
            error_message = tk.Label(self.master, text="Please select a section.", fg="red", bg = "#fff0f5", font=("Arial", 12, "bold"))
            error_message.grid(row=8, column=0, padx=10, pady=10, columnspan=2)
            error_message.after(1000, error_message.destroy)  # hide the error message after 3 seconds
            return

        # Destroy the section selection label and radio buttons
        self.section_label.destroy()
        self.mens_radio.destroy()
        self.womens_radio.destroy()
        self.hats_radio.destroy()
        self.fan_gear_radio.destroy()
        self.textbooks_radio.destroy()
        self.electronics_radio.destroy()
        self.supplies_radio.destroy()
        self.books_radio.destroy()
        self.cashier_radio.destroy()
        self.starbucks_radio.destroy()
        self.clerk_radio.destroy()
        self.section_submit_button.destroy()

        # Create a new frame for radio buttons
        self.checkbox_frame = tk.Frame(self.master, bg = "#fff0f5")
        self.checkbox_frame.grid(row=3, column=0, padx=10, pady=10)

        # Add the item selection label and check boxes. Also, set up the checkboxes to be unchecked and disabled by default so the app recognizes when a checkbox is checked
        self.item_label = tk.Label(self.master, text="Please select what you want to buy. Select at least one.", bg = "#fff0f5", font=("Arial", 12, "bold"))
        self.item_label.grid(row=2, column=0, padx=10, pady=10, columnspan=3)

        self.selected_items = {}
        self.item_values = {
            "Men's Clothing": tk.StringVar(value=""),
            "Women's Clothing": tk.StringVar(value=""),
            "Hats": tk.StringVar(value=""),
            "Fan Gear": tk.StringVar(value=""),
            "Textbooks": tk.StringVar(value=""),
            "Electronics": tk.StringVar(value=""),
            "Supplies": tk.StringVar(value=""),
            "Books": tk.StringVar(value=""),
            "Starbucks": tk.StringVar(value=""),
        }

        self.mens_clothing_check = tk.Checkbutton(self.checkbox_frame, text="Men's Clothing", variable=self.item_values["Men's Clothing"],  onvalue="Men's Clothing", offvalue="", bg="#fff0f5")
        self.mens_clothing_check.grid(row=3, column=0, padx=0, pady=5, sticky="w")
        self.selected_items["Men's Clothing"] = self.item_values["Men's Clothing"]

        self.womens_clothing_check = tk.Checkbutton(self.checkbox_frame, text="Women's Clothing", variable=self.item_values["Women's Clothing"], onvalue="Women's Clothing", offvalue="", bg="#fff0f5")
        self.womens_clothing_check.grid(row=4, column=0, padx=0, pady=5, sticky="w")
        self.selected_items["Women's Clothing"] = self.item_values["Women's Clothing"]

        self.hats_check = tk.Checkbutton(self.checkbox_frame, text="Hats", variable=self.item_values["Hats"], onvalue="Hats", offvalue="", bg="#fff0f5")
        self.hats_check.grid(row=5, column=0, padx=0, pady=0, sticky="w")
        self.selected_items["Hats"] = self.item_values["Hats"]

        self.fan_gear_check = tk.Checkbutton(self.checkbox_frame, text="Fan Gear", variable=self.item_values["Fan Gear"], onvalue="Fan Gear", offvalue="",  bg="#fff0f5")
        self.fan_gear_check.grid(row=6, column=0, padx=0, pady=0, sticky= "w")
        self.selected_items["Fan Gear"] = self.item_values["Fan Gear"]

        self.textbooks_check = tk.Checkbutton(self.checkbox_frame, text="Textbooks", variable=self.item_values["Textbooks"], onvalue="Textbooks", offvalue="",  bg="#fff0f5")
        self.textbooks_check.grid(row=3, column=1, padx=0, pady=0, sticky="w")
        self.selected_items["Textbooks"] = self.item_values["Textbooks"]

        self.electronics_check = tk.Checkbutton(self.checkbox_frame, text="Electronics", variable=self.item_values["Electronics"], onvalue="Electronics", offvalue="", bg="#fff0f5")
        self.electronics_check.grid(row=4, column=1, padx=0, pady=0, sticky= "w")
        self.selected_items["Electronics"] = self.item_values["Electronics"]

        self.supplies_check = tk.Checkbutton(self.checkbox_frame, text="Supplies", variable=self.item_values["Supplies"], onvalue="Supplies", offvalue="", bg="#fff0f5")
        self.supplies_check.grid(row=5, column=1, padx=0, pady=0, sticky="w")
        self.selected_items["Supplies"] = self.item_values["Supplies"]

        self.supplies_check = tk.Checkbutton(self.checkbox_frame, text="Books", variable=self.item_values["Books"], onvalue="Books", offvalue="", bg="#fff0f5")
        self.supplies_check.grid(row=6, column=1, padx=0, pady=0, sticky="w")
        self.selected_items["Books"] = self.item_values["Books"]

        self.supplies_check = tk.Checkbutton(self.checkbox_frame, text="Starbucks", variable=self.item_values["Starbucks"], onvalue="Starbucks", offvalue="", bg="#fff0f5")
        self.supplies_check.grid(row=7, column=1, padx=0, pady=0, sticky="w")
        self.selected_items["Starbucks"] = self.item_values["Starbucks"]

        self.item_submit_button = tk.Button(self.master, text="Find your way!", command=self.on_checkbox_submit, bg = "#d0f0c0", font=("Arial", 10, "bold"))
        self.item_submit_button.grid(row=7, column=0, padx=10, pady=10, columnspan=2)
    