# pandas-learning-journal
My personal log of pandas learning – cheat sheets, exercises, examples, and key takeaways.

## 📚 Overview
This repository contains my journey learning pandas, a powerful data manipulation library for Python. It includes practical examples, exercises, and key concepts I've learned along the way.

## 🗂️ Contents

### Jupyter Notebooks
- **`pandas-pract.ipynb`** - Main practice notebook with data cleaning examples

## 📖 Learning Topics

### 1. Data Cleaning Fundamentals

#### Removing Duplicate Data
- **Problem**: Duplicate rows can skew analysis results
- **Solution**: Use `drop_duplicates()` function

**Key Concepts:**
- **Default behavior**: Considers ALL columns to detect duplicates
- **Subset parameter**: Specify which columns to consider for duplicate detection
- **Keep parameter**: Control which duplicate to keep (`'first'`, `'last'`, or `False`)

**Examples:**
- Remove duplicates based on ALL columns (default behavior)
- Remove duplicates based on specific column(s) using subset parameter
- Keep last occurrence instead of first using keep='last'
- Remove all duplicates using keep=False

## 🛠️ Installation & Setup

### Prerequisites
- Python 3.x
- pip package manager

### Required Packages
- pandas
- numpy  
- jupyter

## 📝 Key Takeaways

### Data Cleaning Best Practices
1. **Always check for duplicates** before analysis
2. **Understand your data** - know which columns should be unique
3. **Use subset parameter** when you only want to consider specific columns
4. **Document your cleaning steps** for reproducibility

### Common Pandas Functions
- drop_duplicates() - Remove duplicate rows
- dropna() - Remove missing values
- fillna() - Fill missing values
- replace() - Replace values
- astype() - Convert data types

## 🎯 Learning Goals
- [x] Basic data cleaning with pandas
- [x] Understanding duplicate removal
- [ ] Handling missing data
- [ ] Data type conversions
- [ ] Data filtering and selection
- [ ] Grouping and aggregation
- [ ] Data visualization with pandas

## 📚 Additional Resources

### Official Documentation
- [Pandas Documentation](https://pandas.pydata.org/docs/)
- [Pandas User Guide](https://pandas.pydata.org/docs/user_guide/index.html)

### Learning Resources
- [Pandas Tutorial](https://pandas.pydata.org/docs/getting_started/intro_tutorials/index.html)
- [10 Minutes to Pandas](https://pandas.pydata.org/docs/user_guide/10min.html)

### Cheat Sheets
- [Pandas Cheat Sheet](https://pandas.pydata.org/Pandas_Cheat_Sheet.pdf)
- [Data Wrangling with Pandas](https://pandas.pydata.org/Pandas_Cheat_Sheet.pdf)

## 🤝 Contributing
This is a personal learning journal, but suggestions and corrections are welcome!

## 📄 License
This project is for educational purposes.

---
*Last updated: $(date)*
