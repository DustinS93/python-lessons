# PUZZLE_INDEX.md

Concept → puzzle file map. Consult when Dustin is stuck on a concept — point
him to the puzzle that covered it. Update after every completed puzzle.
Never repeat a concept already covered here.

| Concept | Puzzle file(s) |
|---|---|
| print vs return, parameters, default params | `functions/describe_pet.py` |
| functions calling functions, return values as args | `functions/bill_splitter.py`, `basics/temp_converter.py` |
| type conversion — str(), int(), float() | `basics/temp_converter.py` |
| conditionals — if/elif/else | `basics/grade_checker.py` |
| input(), int(input()) | `basics/ticket_price.py` |
| scope — local vs global | `functions/the_vault.py` |
| lists — creating, indexing, len(), for loops | `lists_dicts/the_shopping_list.py`, `loops/the_countdown.py` |
| for loop — counter pattern + conditionals | `loops/the_grade_book.py` |
| list methods — .append(), .remove(), .pop(), in | `lists_dicts/grocery_cart.py` |
| for loop + while loop on a list with input | `loops/inventory_check.py` |
| while loop — while condition | `loops/while_countdown.py` |
| while True + break (looping a cart) | `loops/grocery_cart_v2.py` |
| while True + break (menu loop) | `loops/menu_loop.py` |
| return inside a for loop | `functions/check_password.py` |
| modifying list items — list[i] = value | `lists_dicts/mark_done.py` |
| storing return value — result = function() | `functions/name_badge.py` |
| file I/O — open, with, read, write, readlines, strip | `files_errors/goal_saver.py` |
| dictionary basics — creating, accessing, updating | `lists_dicts/student_record.py` |
| try/except ValueError — error handling on user input | `files_errors/number_picker.py` |
| float — decimal numbers for money, storing return value | `basics/tip_calculator.py` |
| f-strings — formatting variables and floats inside strings | `basics/receipt_printer.py` |
| list of dicts — accessing fields, passing to functions, `.capitalize()` | `lists_dicts/menu_board.py` |
| accumulator pattern — summing a value across a list of dicts | `lists_dicts/score_total.py` |
| grouping and accumulating — dict of totals, looping to print with `.keys()` | `lists_dicts/category_totals.py` |
| saving and loading a list of dicts to/from a file — round-trip via comma-separated .txt | `files_errors/movie_log.py`, `files_errors/workout_log.py` |
| try/except ValueError + range validation — checking input falls within 1 to 10 | `files_errors/input_validator.py` |
| GUI window + widgets — CustomTkinter CTk(), CTkLabel, CTkButton, .pack(), mainloop() | `gui/my_first_window.py` |
| GUI layout — .grid(row, column), row=down/column=right, no pack/grid mixing | `gui/layout_practice.py` |
| GUI callbacks — `command=` wiring a button to a function, `.configure(text=)`, `global` in a callback | `gui/click_counter.py` |
| GUI input — `CTkEntry`, `.get()` to read typed text, update a label with an f-string | `gui/greeter_gui.py` |
| Flask first route — `Flask(__name__)`, `@app.route("/")`, view function, `app.run()`, localhost in browser | `flask_app/hello_flask.py` |
| Flask templates — `render_template`, `templates/` + `static/` folders, linking CSS, `{{ }}` value injection (Jinja2) | `flask_app/` (templates/about.html + static/style.css) |
| Writing your own class — `class`, `__init__`, `self`, attributes, a method using `self` | `oop/expense_class.py` |
| Class from scratch — `__init__` stores starting data, methods take an `amount` parameter and read+write `self.x`; method vs parameter | `oop/bank_account.py` |
| Class holding a list — `self.attr = []` in `__init__`, method appends via parameter (no `input()` inside), for loop in `show` | `oop/playlist.py` |
| Command-line arguments — `sys.argv`, running a script from the terminal, `argv[1]` as first arg, script vs REPL printing | `scripting/greet.py` |
| Read a file whose path comes from `sys.argv[1]` — `open(argv[1])`, `.read()` → one string, `.split()` + `len()` to count words | `scripting/wordcount.py` |
| Scan a folder — `os.listdir(folder)` → list of names, `for` loop + `if name.endswith(".md")` filter, folder path from `sys.argv[1]` | `scripting/list_notes.py` |
| Zero-based indexing — `[0]` first char/item, `[-1]` last, out-of-range `IndexError`, joining two indexes with `+` | `basics/first_last.py` |
| Slicing — `[start:end]` grabs a range, end **excluded**; blank start/end; negative-start slice `[-2:]` for last N | `basics/slice_it.py` |
| Building strings — `+` concatenation (same-type only, `str()` to add a number), vs f-strings (auto-convert, cleaner) | `basics/greeting.py` |
| String methods — `object.method()` shape, `.strip()`/`.upper()`/`.replace()`, **immutability** (original never changes), method chaining + why chain order matters | `basics/shout.py` |
| List methods — `.append()`, `.remove(value)` vs `.pop(index)`, lists are **mutable** (change in place), in-place methods return `None`, `len()` live vs snapshot, avoid shadowing built-ins | `lists_dicts/todo.py` |
| Loops — `for` over a list, `range(n)` / `range(start, end)` (end excluded, same as slicing), looping by index with `range(len(x))`, `i` = position vs `x[i]` = item, shifting the display with `i + 1` (never the index) | `loops/count_up.py` |
| Conditionals — `if`/`elif`/`else` chain, comparison operators, ordering tests most-restrictive-first, chain runs at most ONE branch, boundary testing (`>=` includes the number), placing a line inside a branch vs outside the chain, `return` vs `print` from a function | `basics/grade.py` |
| Dicts deeper — accumulator dict (counting), `in` searches KEYS only, add-vs-update with the same syntax, `KeyError` vs `IndexError` (dicts have no positions), `.items()` + tuple unpacking (`for k, v in ...`), views vs snapshots, tuples are immutable | `lists_dicts/tally.py` |
| Functions — parameter vs argument, a function is an object (parens invoke it), local scope + `NameError`, shadowing a global, no `return` → returns `None` (`None + None` TypeError), `return` exits the whole function so it goes AFTER the loop, string accumulator (`""` + concat), nested calls | `functions/helper.py` |
| CAPSTONE — a function that builds and **returns** a dict, single responsibility (one function per job), a function calling another function, `[::-1]` in a report, `print()` around a `None`-returning function, accumulator created inside the function not outside | `functions/word_stats.py` |
