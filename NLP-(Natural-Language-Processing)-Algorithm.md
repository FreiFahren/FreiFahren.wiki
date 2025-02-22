This sophisticated NLP algorithm transforms unstructured text messages about transit observations into structured data objects. It employs a multi-stage parsing approach, prioritizing high-confidence information to progressively narrow down and validate subsequent data points.
## Input and Output
The algorithm processes natural language inputs like:
`"Now at Alex on U8 to Gesundbrunnen"`
And produces structured report objects:
```
Report {
    line: "U8",
    station: "Alexanderplatz",
    direction: "Gesundbrunnen"
}
```
## Core Processing Pipeline
### 1. Line Detection
The algorithm begins by identifying transit line information, as this is typically the most reliably formatted data point in user messages. Using pattern matching, it extracts standardized line identifiers:
`find_line("Now at Alex on U8 to Gesundbrunnen", lines) -> "U8"`

### 2. Direction Detection
With the line identified, the algorithm narrows its search space to only valid terminal stations for that line. The direction parsing involves:
1. Scanning for directional keywords ("to", "towards", "direction", etc.)
2. Analyzing the surrounding context through a multi-step process:
	- Check text following the directional keyword: `find_station("to Gesundbrunnen", u8_stations)
	- If needed, Examine text with the word preceding the keyword: `find_station("U8 to Gesundbrunnen", u8_stations)
	- If needed, expand search to all possible stations: `find_station("to Gesundbrunnen", all_stations)`

### 3. Station Detection
The station identification represents the algorithm's most sophisticated component, combining:
1. Named Entity Recognition (NER)
	- We have trained our own NER model on Data from the telegram group
	- But it is possible to use the spacy NER models and search for GPE (Geopolitical Entites)
2. Fuzzy String Matching
	- Handles abbreviations and common variations
	- Utilizes synonym mapping (e.g., "Alex" → "Alexanderplatz")

Example process:
```
# Remove direction to avoid detecting it as a station
input_text = "Now at Alex on U8 to"

# NER extraction
ner_results = NER_model(input_text) -> ["Alex"]

# Fuzzy matching against station database
fuzzy_match("Alex", stations_with_synonyms) -> "Alexanderplatz"
```

### Post-Processing and Validation
The initial output undergoes additional validation to ensure operational accuracy:
```
Initial Report {
    line: "U8",
    station: "Alexanderplatz",
    direction: "Gesundbrunnen"
}
```

The backend system performs final validation, our case it would reset the direction to Wittenau as Gesundbrunnen is not a valid final station and thus not a valid direction for the u8.
