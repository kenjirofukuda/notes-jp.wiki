```mermaid
---
config:
  layout: elk
title:  GDS container relation
---
erDiagram
	direction LR
	Library {
	}
	Structure {
	}
	Element {
	}

	Library||--|{Structure:"  "
	Structure||--|{Element:"  "
```