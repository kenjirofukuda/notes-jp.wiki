
- https://docs.github.com/ja/get-started/writing-on-github/working-with-advanced-formatting/creating-diagrams

# 概念的関連

```mermaid
erDiagram
	direction LR
	Employer {

	}

	Job {

	}

	Tag {

	}

	Employer||--|{Job:"hasMany"
	Job||--|{Tag:"  "
```

# 内部的関連

```mermaid
erDiagram
	direction TB
	Employer {
		integer id UK,PK ""  
		string name UK ""  
	}

	Job {
		integer id UK ""  
		string title  ""  
		string salary  ""  
		integer employer_id FK ""  
	}

	Tag {
		integer id PK,UK ""  
		string name UK ""  
	}

	JobTag {
		integer id UK,PK ""  
		integer job_id FK "rename to 'job_listing_id' in cast."  
		integer tag_id FK ""  
	}

	Employer||--o{Job:"hasMany"
	JobTag||--||Tag:"belongsTo"
	Job}|--|{JobTag:"  "


```

# Tag追加前
```mermaid
erDiagram
	direction TB
	Employer {
		integer id UK,PK ""  
		string name UK ""  
	}

	Job {
		integer id UK ""  
		string title  ""  
		string salary  ""  
		integer employer_id FK ""  
	}

	Employer||--o{Job:"has"


```



