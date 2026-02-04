# Pydantic v2 Mastery Series

A comprehensive hands-on guide to mastering data validation, serialization, and schema management using **Pydantic v2**. This repository breaks down complex concepts into modular, easy-to-understand Python scripts.

## 📚 Table of Contents
* [Core Concepts](#-core-concepts)
* [Validation Logic](#-validation-logic)
* [Advanced Features](#-advanced-features)
* [Serialization](#-serialization)
* [Getting Started](#-getting-started)

---

## 🏗️ Core Concepts

### 1. Basic Models & Data Types
Foundation of defining data schemas using Python type hints.
* **File:** `1_pydantic.py`
* **Key Features:** Basic `BaseModel` usage, handling optional fields, and strict type enforcement.

### 2. Nested Models
Managing complex, hierarchical data structures by nesting models within models.
* **File:** `5_nested_model.py`
* **Key Features:** Defining relationships between entities (e.g., Department and Employee) and validating structured JSON data.

---

## ⚖️ Validation Logic

### 1. Field Validators
Fine-grained control over individual attributes.
* **File:** `2_field_validator.py`
* **Key Features:** Using `@field_validator` to enforce custom business rules (e.g., checking if a score is within a 0-100 range).

### 2. Model Validators
Validating multiple fields that depend on one another.
* **File:** `3_model_validator.py`
* **Key Features:** Using `@model_validator` with `mode='after'` to perform cross-field logic, such as ensuring a 'confirm password' field matches the 'password' field.

---

## 🚀 Advanced Features

### 1. Computed Fields
Dynamically generating data that isn't part of the input.
* **File:** `4_computed_field.py`
* **Key Features:** Using `@computed_field` to calculate values on the fly, such as determining a `total_price` from `price` and `quantity` or calculating `BMI`.

---

## 📤 Serialization

### 1. Model Exporting
Converting Pydantic objects back into standard Python formats.
* **File:** `6_serialization.py`
* **Key Features:** Mastering `.model_dump()` for dictionaries and `.model_dump_json()` for JSON strings, including advanced filtering like `include` and `exclude`.

---

## 🛠️ Getting Started

### Prerequisites
* Python 3.10+
* Pydantic v2

### Installation
```bash
pip install pydantic
