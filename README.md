# JSONParse

A simple Python package for extracting JSON objects from strings and processing JSONL files.

## Features

- Extract the first or last JSON object from a string
- Process JSONL files and extract JSON objects from specified columns
- Robust JSON parsing with error handling
- Support for nested JSON objects and arrays
- No external dependencies - uses only Python standard library

## Installation
```bash
git clone https://github.com/mianzhang/jsonparse.git
cd jsonparse
pip install -e .
```

## Quick Start

### Basic JSON Extraction

```python
import jsonparse

# Extract the last (default) JSON object
text = 'Some text {"name": "John", "age": 30} more text {"city": "NYC"}'
result = jsonparse.extract_valid_json(text)
print(result)  # {"city": "NYC"}

# Extract the first JSON object
result = jsonparse.extract_valid_json(text, position='first')
print(result)  # {"name": "John", "age": 30}
```

### JSONL File Processing

```python
import jsonparse

# Process a JSONL file
jsonparse.parse_jsonl_column(
    input_file='input.jsonl',
    output_file='output.jsonl',
    source_column='raw_text',
    target_column='extracted_json',
    position='last'  # or 'first'
)
```

## License

MIT License 