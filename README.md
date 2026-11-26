# java-gui-item-logging

A desktop Java Swing application for keeping a simple list of items and their quantities, structured with the MVC pattern. The interface text is in Indonesian.

## Features

- Add an item with a name and a quantity
- Delete an item by name
- Edit the quantity of an item by name
- Search the list for an item by name
- Reset (clear) the whole list
- Input validation with dialog messages for empty fields or items that are not found

Items are shown in a table with the columns "Nama Barang" and "Jumlah Barang". Data is kept in memory only and is not persisted between runs.

## Tech stack

- Java
- Swing (`JFrame`, `JTable`, `DefaultTableModel`, `JOptionPane`)

## Structure

```
Driver.java            entry point, wires the view, model and controller
model/Model.java       table model and item operations (add, remove, edit, search, reset)
view/View.java         Swing form and input accessors
control/Control.java   action listeners that connect the view to the model
```

## Run it

With a JDK installed, from the repository root:

```bash
javac Driver.java control/*.java model/*.java view/*.java
java Driver
```
