# Architectural Guidelines: FreeCAD AI Assistant Workbench

This document defines the coding standards for the AI CAD Assistant module. The architecture is strictly based on the official `src/Mod/TemplatePyMod` pattern from the FreeCAD repository.

The goal of these guidelines is to maintain compatibility with FreeCAD's core codebase, ensure high performance (fast startup times), and maintain strict separation between the application logic (App) and the user interface (GUI).

---

## 1. The Golden Rule: App vs. GUI Separation (Headless vs UI)

FreeCAD can run in two modes: full graphical (`freecad`) and headless/console (`FreeCADCmd`). Our code must support both.

* **App Modules (Logic):** Code operating on math, geometry (`Part`, `Draft`), and AI. **NEVER** import GUI libraries (`FreeCADGui`, `PySide`, `PyQt`) in these files. Doing so will break the headless mode.
* **GUI Modules (Interface):** Code managing buttons, dialogs, and the 3D view. These files are loaded only when FreeCAD starts with the graphical interface.

---

## 2. Directory and File Structure

We break down the code into specialized files according to FreeCAD's C++/Python standards:

```text
AICadAssistant/
├── Init.py                # (App) Core module initialization. Executed always.
├── InitGui.py             # (GUI) Workbench class definition, toolbars, and menus.
├── Commands.py            # (GUI) Logic for buttons and actions (e.g., opening chat, triggering generation).
├── FeaturePython.py       # (App) [Optional] Definitions of custom parametric objects.
├── ViewProvider.py        # (GUI) [Optional] Visual representation of FeaturePython objects in the tree view.
├── Resources/             # Directory for assets.
│   ├── icons/             # Icons in .svg (preferred) or .png format.
│   └── translations/      # Localization files (.ts, .qm).
└── backend/               # OUR AI LOGIC MODULE (App)
    ├── requirements.txt   # Python dependencies for AI (e.g., openai, langchain).
    ├── knowledge_base/    # Directory for .txt files containing RAG knowledge.
    ├── chroma_db/         # Locally generated vector database.
    ├── rag_builder.py     # Script to build the vector database.
    └── agent_core.py      # Main LLM communication engine.
```

---

## 3. Lazy Loading – CRITICAL!

FreeCAD loads all workbenches on startup. If you import heavy libraries (e.g., `openai`, `langchain`, `torch`) at the top of `InitGui.py` or `Commands.py`, FreeCAD's startup time will increase by several seconds.

**Rule:** Import heavy libraries and backend modules **only when they are needed** (e.g., inside the `Activated` method of a command).

**BAD:**
```python
import FreeCAD
import FreeCADGui
from openai import OpenAI # BAD! Will slow down application startup.

class AICadGenerateCommand:
    def Activated(self):
        # ...
```

**GOOD:**
```python
import FreeCAD
import FreeCADGui

class AICadGenerateCommand:
    def Activated(self):
        from openai import OpenAI # Import executed only after button click
        from backend.agent_core import generate_model
        # ...
```

---

## 4. Defining and Registering Commands (`Commands.py`)

Every interactive UI element (toolbar button) must be a separate class registered in the FreeCAD system.

Each command class **must** have the following methods:

* `GetResources(self)`: Returns a dictionary with button metadata (`Pixmap`, `MenuText`, `ToolTip`).
* `Activated(self)`: Code executed when the button is clicked.
* `IsActive(self)`: Returns `True`/`False`. Determines if the button is active (e.g., to force the button to work only when a document is open - `return FreeCAD.ActiveDocument is not None`).

We register commands at the end of the `Commands.py` file using:

```python
FreeCADGui.addCommand('Command_Name', ClassName())
```

---

## 5. Logging and Error Handling

Avoid using the standard `print()` function. Instead, communicate with the user via FreeCAD's built-in console:

* **Standard Info:** `FreeCAD.Console.PrintMessage("Message\n")`
* **Warnings:** `FreeCAD.Console.PrintWarning("Warning\n")`
* **Errors (Red text):** `FreeCAD.Console.PrintError("Critical error\n")`

---

## 6. Naming Conventions

* **Classes:** `CamelCase` (e.g., `AIWorkbench`, `GenerateCommand`).
* **Internal Variables & Methods:** `snake_case` (e.g., `process_prompt()`, `user_input`).
* **Global Variables/Constants:** `UPPER_SNAKE_CASE` (e.g., `MODEL_PATH`).
