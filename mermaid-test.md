
- https://docs.github.com/ja/get-started/writing-on-github/working-with-advanced-formatting/creating-diagrams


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
	Employer ||--|{ Job : has
	

```


