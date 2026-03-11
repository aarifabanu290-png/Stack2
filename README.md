# Stack2
Data Structure Practicle program
6.Stack for Undo Operation (Text Editor)

class Node:
    def __init__(self, data):
        self.data = data
        self.next = None

class UndoStack:
    def __init__(self):
        self.top = None

    def action(self, text):
        new = Node(text)
        new.next = self.top
        self.top = new
        print("Action:", text)

    def undo(self):
        if self.top is None:
            print("Nothing to undo")
        else:
            print("Undo:", self.top.data)
            self.top = self.top.next

u = UndoStack()
u.action("Typed Hello")
u.action("Typed World")
u.undo()

Output:

Patient1 Patient2 Patient3
Patient Checked: Patient1
Patient2 Patient3
