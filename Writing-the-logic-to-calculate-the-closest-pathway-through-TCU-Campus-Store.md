To code the pathway through TCU Campus Store, we carry out these following steps:
The on_checkbox_submit() function contains the logic for finding the shortest path through TCU campus store to find the selected items. When the user submits their selections, the function first checks if at least one item has been selected. If not, it displays an error message. If items have been selected, it displays a success message with the selected items and then proceeds to find the shortest path.

The distance between each item in the store is predefined in a distance_dict, where each item is mapped to a distance value. The distance values represent the order in which the user should visit the items, with lower numbers being closer to the entrance and higher numbers being farther away.

The function begins by extracting the selected items from the selected_items dictionary and creating a number_list that contains the distance value of each item in the order that they were selected. The number_list is sorted in descending order to create a list of items that need to be visited in descending order of distance value.

The function then creates a sorted_items list, which is the same as the number_list, but contains the actual item names instead of their distance values. This is achieved by iterating over the distance_dict and checking if the distance value of an item matches a value in number_list, and if so, adding the corresponding item to sorted_items.

Next, the function destroys the "Next" button and creates a message string that contains instructions for the user. The message begins by stating the user's starting position, which is the section that they selected from the dropdown menu. The message then lists the instructions for finding each item in the order specified by the sorted_items list. The instructions include whether to go to the first or second floor, and which item to go to.

The message is constructed using a loop that iterates over the number_list. For each item in the list, the loop appends the corresponding instruction to the message string, with additional formatting based on the item's position in the list. For example, the first instruction starts with "To find your item(s), please follow the following instructions:", and subsequent instructions start with "Second,", "Third,", etc.

The function returns the message string, which is displayed to the user in a message box.

This is the source code:

***

def on_checkbox_submit(self):
        selected = [item for item in self.selected_items.keys() if self.selected_items[item].get()]
        if len(selected) == 0:
            messagebox.showerror("Error", "Please select at least one item.")
        else:
            messagebox.showinfo("Success", f"Selected items: {', '.join(selected)}")
            # Get the selected section
            selected_section = self.selected_section.get()

            #Write the logic for the shortest path through TCU campus store
            distance_dict = {"Cashier": 1, "Starbucks": 2, "Hats": 3, "Men's Clothing": 4, "Women's Clothing": 5, "Fan Gear": 6, "Supplies": 7, "Electronics": 8, "Textbooks": 9, "Books": 10, "Clerk": 11}

            '''The logic for finding the shortest path is as follows: if the selected list match the item in distance dict,
            then the application will record the numbers of the selected items and sort them highest to lowest.
            This means that the user will just go to the location with the highest number, the second highest, etc. and down to the last definitive location, which is the cashier'''

            #Match number in distance_dict with item in selected list
            number_list = []
            for item in selected:
                number_list.append(distance_dict[item])
            #Sort the number list from largest to smallest
            number_list.sort(reverse=True)
   
            #Match the number in number list with the items in distance dict
            sorted_items = []
            for number in number_list:
                for item in distance_dict:
                    if number == distance_dict[item]:
                        sorted_items.append(item)
           
            #Destroy Next button
            self.item_submit_button.destroy()

            # Display the selected section and items and the instructions for the user
            message = f"You're going from the {selected_section}. "
            for i in range(len(number_list)):
                if i == 0:
                    message += f"To find your item(s), please follow the following instructions:\n"
                    if sorted_items[0] == selected_section:
                        message += f"You're already at the {selected_section} section, so go to the next step;"
                    else:
                        if sorted_items[0] == "Cashier" or sorted_items[0] == "Starbucks" or sorted_items[0] == "Fan Gear" or sorted_items[0] == "Women's Clothing" or sorted_items[0] == "Men's Clothing" or sorted_items[0] == "Hats":
                            message += f"First, go to the first floor"
                        if sorted_items[0] ==  "Supplies" or sorted_items[0] == "Electronics" or sorted_items[0] == "Textbooks" or sorted_items[0] == "Books" or sorted_items[0] == "Clerk":
                            message += f"First, go to the second floor"
                        message += f" and go to {sorted_items[0]};"
                elif i == 1:
                    message += f"\n Second,"
                    if "go to the first floor" in message:
                        if sorted_items[1] ==  "Supplies" or sorted_items[1] == "Electronics" or sorted_items[1] == "Textbooks" or sorted_items[1] == "Books" or sorted_items[1] == "Clerk":
                            message += f" go to the second floor and"
                    elif "go to the second floor" in message:
                        if sorted_items[1] == "Cashier" or sorted_items[1] == "Starbucks" or sorted_items[1] == "Fan Gear" or sorted_items[1] == "Women's Clothing" or sorted_items[1] == "Men's Clothing" or sorted_items[1] == "Hats":
                            message += f" go to the first floor and"
                    message += f" go to {sorted_items[1]};"
                elif i == 2:
                    message += f"\n Third,"
                    if "go to the first floor" in message:
                        if sorted_items[2] ==  "Supplies" or sorted_items[2] == "Electronics" or sorted_items[2] == "Textbooks" or sorted_items[2] == "Books" or sorted_items[2] == "Clerk":
                            message += f" go to the second floor and"
                    elif "go to the second floor" in message:
                        if sorted_items[2] == "Cashier" or sorted_items[2] == "Starbucks" or sorted_items[2] == "Fan Gear" or sorted_items[2] == "Women's Clothing" or sorted_items[2] == "Men's Clothing" or sorted_items[2] == "Hats":
                            message += f" go to the first floor and"
                    message += f" go to {sorted_items[2]};"
                elif i == 3:
                    message += f"\n Fourth,"
                    if "go to the first floor" in message:
                        if sorted_items[3] ==  "Supplies" or sorted_items[3] == "Electronics" or sorted_items[3] == "Textbooks" or sorted_items[3] == "Books" or sorted_items[3] == "Clerk":
                            message += f" go to the second floor and"
                    elif "go to the second floor" in message:
                        if sorted_items[3] == "Cashier" or sorted_items[3] == "Starbucks" or sorted_items[3] == "Fan Gear" or sorted_items[3] == "Women's Clothing" or sorted_items[3] == "Men's Clothing" or sorted_items[3] == "Hats":
                            message += f" go to the first floor and"
                    message += f" go to {sorted_items[3]};"      
                elif i == 4:
                    message += f"\n Fifth,"
                    if "go to the first floor" in message:
                        if sorted_items[4] ==  "Supplies" or sorted_items[4] == "Electronics" or sorted_items[4] == "Textbooks" or sorted_items[4] == "Books" or sorted_items[4] == "Clerk":
                            message += f" go to the second floor and"
                    elif "go to the second floor" in message:
                        if sorted_items[4] == "Cashier" or sorted_items[4] == "Starbucks" or sorted_items[4] == "Fan Gear" or sorted_items[4] == "Women's Clothing" or sorted_items[4] == "Men's Clothing" or sorted_items[4] == "Hats":
                            message += f" go to the first floor and"
                    message += f" go to {sorted_items[4]};"  
                elif i == 5:
                    message += f"\n Sixth,"
                    if "go to the first floor" in message:
                        if sorted_items[5] ==  "Supplies" or sorted_items[5] == "Electronics" or sorted_items[5] == "Textbooks" or sorted_items[5] == "Books" or sorted_items[5] == "Clerk":
                            message += f" go to the second floor and"
                    elif "go to the second floor" in message:
                        if sorted_items[5] == "Cashier" or sorted_items[5] == "Starbucks" or sorted_items[5] == "Fan Gear" or sorted_items[5] == "Women's Clothing" or sorted_items[5] == "Men's Clothing" or sorted_items[5] == "Hats":
                            message += f" go to the first floor and"
                    message += f" go to {sorted_items[5]};"  
                elif i == 6:
                    message += f"\n Seventh,"
                    if "go to the first floor" in message:
                        if sorted_items[6] ==  "Supplies" or sorted_items[6] == "Electronics" or sorted_items[6] == "Textbooks" or sorted_items[6] == "Books" or sorted_items[6] == "Clerk":
                            message += f" go to the second floor and"
                    elif "go to the second floor" in message:
                        if sorted_items[6] == "Cashier" or sorted_items[6] == "Starbucks" or sorted_items[6] == "Fan Gear" or sorted_items[6] == "Women's Clothing" or sorted_items[6] == "Men's Clothing" or sorted_items[6] == "Hats":
                            message += f" go to the first floor and"
                    message += f" go to {sorted_items[6]};"  
                elif i == 7:
                    message += f"\n Eighth,"
                    if "go to the first floor" in message:
                        if sorted_items[7] ==  "Supplies" or sorted_items[7] == "Electronics" or sorted_items[7] == "Textbooks" or sorted_items[7] == "Books" or sorted_items[7] == "Clerk":
                            message += f" go to the second floor and"
                    elif "go to the second floor" in message:
                        if sorted_items[7] == "Cashier" or sorted_items[7] == "Starbucks" or sorted_items[7] == "Fan Gear" or sorted_items[7] == "Women's Clothing" or sorted_items[7] == "Men's Clothing" or sorted_items[7] == "Hats":
                            message += f" go to the first floor and"
                    message += f" go to {sorted_items[7]};"
                elif i == 8:
                    message += f"\n Ninth,"
                    if "go to the first floor" in message:
                        if sorted_items[8] ==  "Supplies" or sorted_items[8] == "Electronics" or sorted_items[8] == "Textbooks" or sorted_items[8] == "Books" or sorted_items[8] == "Clerk":
                            message += f" go to the second floor and"
                    elif "go to the second floor" in message:
                        if sorted_items[8] == "Cashier" or sorted_items[8] == "Starbucks" or sorted_items[8] == "Fan Gear" or sorted_items[8] == "Women's Clothing" or sorted_items[8] == "Men's Clothing" or sorted_items[8] == "Hats":
                            message += f" go to the first floor and"
                    message += f" go to {sorted_items[8]};"

            message += f"\n Finally, go to the cashier on the first floor and pay for your items."
           
            message_label = tk.Label(self.master, text=message, bg="#fff0f5")
            message_label.grid(row=8, column=0, padx=10, pady=10, columnspan=2)