# DatabentoNQ Documentation Index

**Welcome to the DatabentoNQ documentation!**

This index provides quick access to all documentation files in the repository, organized by category and type.

**Last Updated:** 2025-11-18
**Total Documentation Files:** 43
**Total Source Files Documented:** 18

---

## Quick Navigation

- [Global Documentation](#global-documentation)
- [Root Level Files](#root-level-files)
- [Fund Management Module](#fund-management-module)
- [Resource Directory](#resource-directory)
- [How to Use This Documentation](#how-to-use-this-documentation)

---

## Global Documentation

These files provide repository-wide documentation and comprehensive references.

### Essential Reading

| Document | Description | Type |
|----------|-------------|------|
| [**README.md**](README.md) | Documentation navigation guide - START HERE | Guide |
| [**comprehensive_book.md**](comprehensive_book.md) | Complete repository documentation book (5,000+ words) | Book |
| [**keywords.md**](keywords.md) | Global keyword index (150+ keywords, A-Z sorted) | Reference |
| [**verification_report.md**](verification_report.md) | Documentation verification and statistics | Report |

### Quick Links

- **New Users?** → Start with [README.md](README.md)
- **Looking for a specific term?** → See [keywords.md](keywords.md)
- **Want comprehensive overview?** → Read [comprehensive_book.md](comprehensive_book.md)
- **Need statistics?** → Check [verification_report.md](verification_report.md)

---

## Root Level Files

Documentation for core application modules in the repository root.

### Application Core

| File | Documentation | Keywords | Description |
|------|--------------|----------|-------------|
| **main.py** | [main_docs.md](main_docs.md) | [main_kw.md](main_kw.md) | Main trading application with real-time visualization |
| **databento_client.py** | [databento_client_docs.md](databento_client_docs.md) | [databento_client_kw.md](databento_client_kw.md) | Databento Live API wrapper and subscription manager |
| **audio_manager.py** | [audio_manager_docs.md](audio_manager_docs.md) | [audio_manager_kw.md](audio_manager_kw.md) | Scheduled audio notifications for market events |
| **plot_test.py** | [plot_test_docs.md](plot_test_docs.md) | [plot_test_kw.md](plot_test_kw.md) | Historical data simulation and backtesting |

### Logging Infrastructure

| File | Documentation | Keywords | Description |
|------|--------------|----------|-------------|
| **logging_utils.py** | [logging_utils_docs.md](logging_utils_docs.md) | [logging_utils_kw.md](logging_utils_kw.md) | Custom logging with rotation and console output |
| **log_handler.py** | [log_handler_docs.md](log_handler_docs.md) | [log_handler_kw.md](log_handler_kw.md) | Multiprocessing log handler for centralized logging |

### Project Documentation

| File | Documentation | Keywords | Description |
|------|--------------|----------|-------------|
| **README.md** | [README_docs.md](README_docs.md) | [README_kw.md](README_kw.md) | Project README file |

---

## Fund Management Module

Documentation for the fund_management/ directory containing position sizing, risk management, and analytics tools.

### Module Overview

| Document | Type | Description |
|----------|------|-------------|
| [**fund_management/index.md**](fund_management/index.md) | Index | Module file listing and navigation |
| [**fund_management/doc.md**](fund_management/doc.md) | Guide | Architecture, philosophy, and best practices |
| [**fund_management/sub.md**](fund_management/sub.md) | Summary | Quick reference summary |

### Position Sizing & Risk

| File | Documentation | Keywords | Description |
|------|--------------|----------|-------------|
| **fund_management.py** | [fund_management/fund_management_docs.md](fund_management/fund_management_docs.md) | [fund_management/fund_management_kw.md](fund_management/fund_management_kw.md) | Optimal f position sizing with statistical validation |
| **monte_carlo.py** | [fund_management/monte_carlo_docs.md](fund_management/monte_carlo_docs.md) | [fund_management/monte_carlo_kw.md](fund_management/monte_carlo_kw.md) | Monte Carlo simulation for prop firm evaluation |

### Database Management

| File | Documentation | Keywords | Description |
|------|--------------|----------|-------------|
| **check.py** | [fund_management/check_docs.md](fund_management/check_docs.md) | [fund_management/check_kw.md](fund_management/check_kw.md) | Database schema verification and initialization |
| **insert_db.py** | [fund_management/insert_db_docs.md](fund_management/insert_db_docs.md) | [fund_management/insert_db_kw.md](fund_management/insert_db_kw.md) | Safe trade data insertion with validation |
| **create_db.ipynb** | [fund_management/create_db_ipynb_docs.md](fund_management/create_db_ipynb_docs.md) | [fund_management/create_db_ipynb_kw.md](fund_management/create_db_ipynb_kw.md) | Jupyter notebook for CSV to SQLite ETL |

### Options Analytics

| File | Documentation | Keywords | Description |
|------|--------------|----------|-------------|
| **gamma_T.py** | [fund_management/gamma_T_docs.md](fund_management/gamma_T_docs.md) | [fund_management/gamma_T_kw.md](fund_management/gamma_T_kw.md) | Put option gamma and time decay analysis |
| **ganma.py** | [fund_management/ganma_docs.md](fund_management/ganma_docs.md) | [fund_management/ganma_kw.md](fund_management/ganma_kw.md) | Gamma comparison across volatilities |

### Trading Tools

| File | Documentation | Keywords | Description |
|------|--------------|----------|-------------|
| **position_timemanegment.py** | [fund_management/position_timemanegment_docs.md](fund_management/position_timemanegment_docs.md) | [fund_management/position_timemanegment_kw.md](fund_management/position_timemanegment_kw.md) | Time-based audio notifications for discipline |

### Audio Resources

| File | Documentation | Description |
|------|--------------|-------------|
| **4minutes.wav** | [fund_management/4minutes_wav_docs.md](fund_management/4minutes_wav_docs.md) | 4-minute timer notification (448 KB) |
| **5minutes.wav** | [fund_management/5minutes_wav_docs.md](fund_management/5minutes_wav_docs.md) | 5-minute interval timer (595 KB) |

---

## Resource Directory

Documentation for the resorce/ directory containing multimedia assets.

### Resource Overview

| Document | Type | Description |
|----------|------|-------------|
| [**resorce/index.md**](resorce/index.md) | Index | Resource directory file listing |
| [**resorce/doc.md**](resorce/doc.md) | Guide | Audio notification system documentation |
| [**resorce/sub.md**](resorce/sub.md) | Summary | Quick reference summary |

### Audio Files

| File | Documentation | Description |
|------|--------------|-------------|
| **NY市場前朝礼.wav** | [resorce/NY市場前朝礼_wav_docs.md](resorce/NY市場前朝礼_wav_docs.md) | NY Market pre-opening announcement (1.9 MB, Japanese) |

---

## How to Use This Documentation

### For New Users

**Recommended Reading Order:**

1. **Start Here:** [README.md](README.md) - Understanding the documentation structure
2. **Overview:** [comprehensive_book.md](comprehensive_book.md) - System architecture and features
3. **Specific Topics:** Individual `_docs.md` files for detailed information
4. **Quick Reference:** [keywords.md](keywords.md) for term lookup

### For Developers

**Development Workflow:**

1. **Architecture:** Read [comprehensive_book.md](comprehensive_book.md) for system design
2. **Module Details:** Consult folder `doc.md` files for module philosophy
3. **Code Details:** Reference individual `_docs.md` files
4. **API Reference:** Use `_kw.md` files for function/class lookup

### For Researchers

**Research Workflow:**

1. **Algorithms:** See [fund_management/doc.md](fund_management/doc.md) for mathematical foundations
2. **Implementation:** Check individual `_docs.md` for code walkthrough
3. **Keywords:** Use [keywords.md](keywords.md) for terminology
4. **Statistics:** Review [verification_report.md](verification_report.md) for metrics

### Finding Information

**By Category:**
- **Trading System:** [main_docs.md](main_docs.md), [databento_client_docs.md](databento_client_docs.md)
- **Position Sizing:** [fund_management/fund_management_docs.md](fund_management/fund_management_docs.md)
- **Risk Analysis:** [fund_management/monte_carlo_docs.md](fund_management/monte_carlo_docs.md)
- **Options:** [fund_management/gamma_T_docs.md](fund_management/gamma_T_docs.md), [fund_management/ganma_docs.md](fund_management/ganma_docs.md)
- **Database:** [fund_management/check_docs.md](fund_management/check_docs.md), [fund_management/insert_db_docs.md](fund_management/insert_db_docs.md)

**By Keyword:**
- Use [keywords.md](keywords.md) for alphabetical lookup (150+ keywords)
- Each keyword links to relevant documentation
- Keywords organized A-Z with cross-references

**By File Type:**
- **Python Modules:** 13 files with `_docs.md` and `_kw.md`
- **Jupyter Notebooks:** 1 file with `_docs.md` and `_kw.md`
- **Audio Files:** 3 files with `_docs.md`
- **Markdown:** 1 file with `_docs.md` and `_kw.md`

---

## Documentation File Types

### Individual File Documentation

**Format:** `{filename}_docs.md`

**Contents:**
- File metadata (path, type, lines, language)
- High-level overview and purpose
- Key features and capabilities
- Detailed code walkthrough
- Class and function documentation
- Usage examples
- Dependencies
- Related files
- Best practices

**Examples:** [main_docs.md](main_docs.md), [databento_client_docs.md](databento_client_docs.md)

### Keyword Indexes

**Format:** `{filename}_kw.md`

**Contents:**
- Alphabetically sorted keywords (A-Z)
- Type classification (Class, Function, Method, etc.)
- Brief descriptions
- Documentation links
- Related terms
- Source file attribution

**Examples:** [main_kw.md](main_kw.md), [databento_client_kw.md](databento_client_kw.md)

### Folder Indexes

**Format:** `{folder}/index.md`

**Contents:**
- Directory overview
- File listings with descriptions
- Module categorization
- Quick start guides
- Dependency information
- Related documentation links

**Examples:** [fund_management/index.md](fund_management/index.md), [resorce/index.md](resorce/index.md)

### Folder Documentation

**Format:** `{folder}/doc.md`

**Contents:**
- Module purpose and philosophy
- Core concepts and algorithms
- Architecture diagrams
- Data flow documentation
- Best practices
- Performance considerations
- Common workflows

**Examples:** [fund_management/doc.md](fund_management/doc.md), [resorce/doc.md](resorce/doc.md)

### Folder Summaries

**Format:** `{folder}/sub.md`

**Contents:**
- Quick reference summary
- File counts and statistics
- One-line file descriptions
- Quick links

**Examples:** [fund_management/sub.md](fund_management/sub.md), [resorce/sub.md](resorce/sub.md)

---

## Documentation Statistics

### Coverage

| Category | Count |
|----------|-------|
| **Total Source Files** | 18 |
| **Python Modules** | 13 |
| **Jupyter Notebooks** | 1 |
| **Audio Files** | 3 |
| **Markdown Files** | 1 |
| **Documentation Files** | 43 |
| **Keywords Indexed** | 150+ |

### File Breakdown

**Root Level:**
- Source files: 7
- Documentation files: 14 (_docs.md + _kw.md)

**fund_management/:**
- Source files: 10 (8 Python + 1 notebook + 1 audio pair)
- Documentation files: 24

**resorce/:**
- Source files: 1 (audio)
- Documentation files: 4

**Global:**
- Documentation files: 5 (README, index, keywords, book, report)

---

## Cross-References

### Documentation Relationships

```
comprehensive_book.md (main reference)
    │
    ├── Chapters link to → individual _docs.md files
    │
    ├── Keywords reference → keywords.md
    │
    └── Statistics from → verification_report.md

keywords.md (term lookup)
    │
    ├── Compiled from → all _kw.md files
    │
    └── Links to → _docs.md files

index.md (this file)
    │
    ├── Links to → all documentation
    │
    └── Navigation for → entire docs/ directory

verification_report.md (quality assurance)
    │
    ├── Validates → all documentation files
    │
    └── Reports on → coverage and quality
```

### Navigation Paths

**Top-Down:**
1. index.md → folder index.md → individual _docs.md
2. comprehensive_book.md → sections → _docs.md

**Bottom-Up:**
1. _docs.md → folder doc.md → comprehensive_book.md
2. _kw.md → keywords.md → related _docs.md

**Horizontal:**
1. _docs.md → related files section → other _docs.md
2. folder index.md → sibling folders → other indexes

---

## Maintenance

### Keeping Documentation Updated

**When to Update:**
- New files added to repository
- Code changes affecting functionality
- API changes
- New features added
- Bug fixes with architectural impact

**What to Update:**
1. Affected `_docs.md` files
2. Corresponding `_kw.md` files
3. [keywords.md](keywords.md) if new terms added
4. [comprehensive_book.md](comprehensive_book.md) if major changes
5. [verification_report.md](verification_report.md) statistics
6. This index.md if files added/removed

### Documentation Standards

**All documentation files should:**
- Use proper Markdown formatting
- Include metadata section
- Provide clear descriptions
- Link to related documentation
- Use relative paths for links
- Follow consistent naming conventions
- Include last updated date

---

## Additional Resources

### External Links

- [Databento Python SDK Documentation](https://docs.databento.com/)
- [PyQt5 Documentation](https://www.riverbankcomputing.com/static/Docs/PyQt5/)
- [PyQtGraph Documentation](https://pyqtgraph.readthedocs.io/)
- [NumPy Documentation](https://numpy.org/doc/)
- [Pandas Documentation](https://pandas.pydata.org/docs/)

### Internal Resources

- Repository: `/home/user/DatabentoNQ`
- Documentation: `/home/user/DatabentoNQ/docs`
- Source Code: `/home/user/DatabentoNQ/*.py`
- Fund Management: `/home/user/DatabentoNQ/fund_management/`

---

## Support

### Documentation Questions

For questions about the documentation:
1. Check [README.md](README.md) for navigation guidance
2. Search [keywords.md](keywords.md) for specific terms
3. Review [comprehensive_book.md](comprehensive_book.md) for context
4. Consult individual `_docs.md` files for details

### Code Questions

For questions about the code:
1. Read relevant `_docs.md` file
2. Check `_kw.md` for function/class reference
3. Review folder `doc.md` for architectural context
4. Examine [comprehensive_book.md](comprehensive_book.md) for system overview

---

## Version History

**Version 1.0.0** - 2025-11-18
- Initial documentation generation
- 43 documentation files created
- 18 source files documented
- 150+ keywords indexed
- 100% coverage achieved

---

**Generated:** 2025-11-18
**Documentation System:** DatabentoNQ Documentation Generator
**Total Files:** 43
**Coverage:** 100%
**Status:** Complete
