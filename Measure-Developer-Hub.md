<html>
<body>
<!--StartFragment--><html><head></head><body><h1>📊 Measure Developer Hub</h1>
<p>Welcome to the Measure Developer community! This section is designed for those authoring quality measures, clinical decision support logic, and other CQL-based artifacts.</p>
<hr>
<h2>Getting Started</h2>
<h3>New to CQL?</h3>
<p>CQL is designed to be human-readable. If you can read and understand clinical guidelines, you can learn CQL.</p>
<p><strong>Your roadmap:</strong></p>
<ol>
<li>
<p><strong>Set up your tools</strong></p>
<ul>
<li>Install <a href="https://code.visualstudio.com/">VS Code</a></li>
<li>Add the <a href="https://github.com/cqframework/vscode-cql/wiki/User-Guide">CQL Plugin</a></li>
<li>Optional: Access <a href="https://madie.cms.gov/">MADiE</a> for CMS measure development</li>
</ul>
</li>
<li>
<p><strong>Learn the basics</strong></p>
<ul>
<li>Watch: <a href="https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/wiki/Cooking-with-CQL-Examples">Cooking with CQL Session 63 - Beginning CQL</a></li>
<li>Read: <a href="https://cql.hl7.org/">CQL Specification</a> - Start with Chapter 2 (Language Basics)</li>
<li>Reference: <a href="https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/blob/master/Source/CheatSheet/CQL%20Cheat%20Sheet.pdf">CQL Cheat Sheet</a></li>
</ul>
</li>
<li>
<p><strong>Study examples</strong></p>
<ul>
<li>Browse <a href="https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/wiki/Example-Measures">Example Measures</a></li>
<li>Review <a href="https://ecqi.healthit.gov/ecqms">Current eCQMs</a></li>
<li>Find a measure similar to yours and study its logic</li>
</ul>
</li>
<li>
<p><strong>Follow conventions</strong></p>
<ul>
<li>Apply <a href="https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/wiki/Formatting-Conventions">Formatting Conventions</a></li>
<li>Use <a href="https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/wiki/Authoring-Patterns">Authoring Patterns</a> for your data model</li>
</ul>
</li>
<li>
<p><strong>Get help</strong></p>
<ul>
<li>Ask questions on <a href="https://chat.fhir.org/#narrow/stream/179220-cql">chat.fhir.org #cql</a></li>
<li>Search <a href="https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/wiki/Cooking-with-CQL-Q&amp;A-Index---All-Categories">Cooking with CQL Q&amp;A</a></li>
<li>Email <a href="mailto:ecqi@lantanagroup.com">eCQI Support</a></li>
</ul>
</li>
</ol>
<hr>
<h3>Your First CQL Library</h3>
<p>Here's a simple CQL library structure to get started:</p>
<pre><code class="language-cql">library MyFirstMeasure version '1.0.0'

using FHIR version '4.0.1'

include FHIRHelpers version '4.0.1'

valueset "Diabetes": 'http://cts.nlm.nih.gov/fhir/ValueSet/2.16.840.1.113883.3.464.1003.103.12.1001'

define "Measurement Period":
  Interval[@2024-01-01, @2024-12-31]

define "Patient Has Diabetes":
  exists (
    [Condition: "Diabetes"] C
      where C.clinicalStatus ~ "active"
  )
</code></pre>
<p><strong>Next:</strong> Study the <a href="https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/wiki/Authoring-Patterns">Authoring Patterns</a> for more examples.</p>
<hr>
<hr>
<h2>Core Topics</h2>
<h3>📝 Language Specification</h3>
<p>Complete reference for CQL syntax, operators, and functions.</p>
<ul>
<li><a href="https://claude.ai/chat/b0b74dd4-0b8b-4f10-a763-82b8d8093048#">Data Types</a></li>
<li><a href="https://claude.ai/chat/b0b74dd4-0b8b-4f10-a763-82b8d8093048#">Operators and Functions</a></li>
<li><a href="https://claude.ai/chat/b0b74dd4-0b8b-4f10-a763-82b8d8093048#">Libraries and Dependencies</a></li>
<li><a href="https://claude.ai/chat/b0b74dd4-0b8b-4f10-a763-82b8d8093048#">Terminology Integration</a></li>
</ul>
<h3>✍️ Authoring Guidelines</h3>
<p>Best practices for writing clear, maintainable CQL.</p>
<ul>
<li><a href="https://claude.ai/chat/b0b74dd4-0b8b-4f10-a763-82b8d8093048#">Naming Conventions</a></li>
<li><a href="https://claude.ai/chat/b0b74dd4-0b8b-4f10-a763-82b8d8093048#">Code Organization</a></li>
<li><a href="https://claude.ai/chat/b0b74dd4-0b8b-4f10-a763-82b8d8093048#">Documentation Standards</a></li>
<li><a href="https://claude.ai/chat/b0b74dd4-0b8b-4f10-a763-82b8d8093048#">Performance Considerations</a></li>
</ul>
<h3>📐 Measure Development Patterns</h3>
<p>Common patterns and approaches for quality measure development.</p>
<ul>
<li><a href="https://claude.ai/chat/b0b74dd4-0b8b-4f10-a763-82b8d8093048#">Population Criteria</a></li>
<li><a href="https://claude.ai/chat/b0b74dd4-0b8b-4f10-a763-82b8d8093048#">Stratification</a></li>
<li><a href="https://claude.ai/chat/b0b74dd4-0b8b-4f10-a763-82b8d8093048#">Risk Adjustment</a></li>
<li><a href="https://claude.ai/chat/b0b74dd4-0b8b-4f10-a763-82b8d8093048#">Episode-of-Care Measures</a></li>
</ul>
<h3>🧪 Testing &amp; Validation</h3>
<p>Tools and approaches for validating your CQL.</p>
<ul>
<li><a href="https://claude.ai/chat/b0b74dd4-0b8b-4f10-a763-82b8d8093048#">Unit Testing</a></li>
<li><a href="https://claude.ai/chat/b0b74dd4-0b8b-4f10-a763-82b8d8093048#">Test Case Development</a></li>
<li><a href="https://claude.ai/chat/b0b74dd4-0b8b-4f10-a763-82b8d8093048#">Validation Tools</a></li>
<li><a href="https://claude.ai/chat/b0b74dd4-0b8b-4f10-a763-82b8d8093048#">Common Pitfalls</a></li>
</ul>
<hr>
<h2>Advanced Topics</h2>
<ul>
<li><a href="https://claude.ai/chat/b0b74dd4-0b8b-4f10-a763-82b8d8093048#">Performance Optimization</a></li>
<li><a href="https://claude.ai/chat/b0b74dd4-0b8b-4f10-a763-82b8d8093048#">Complex Clinical Logic</a></li>
<li><a href="https://claude.ai/chat/b0b74dd4-0b8b-4f10-a763-82b8d8093048#">Multi-Source Data Integration</a></li>
<li><a href="https://claude.ai/chat/b0b74dd4-0b8b-4f10-a763-82b8d8093048#">Version Management</a></li>
</ul>
<hr>
<h2>Community &amp; Support</h2>
<ul>
<li><a href="https://claude.ai/chat/b0b74dd4-0b8b-4f10-a763-82b8d8093048#">Discussion Forum</a></li>
<li><a href="https://claude.ai/chat/b0b74dd4-0b8b-4f10-a763-82b8d8093048#">Office Hours</a></li>
<li><a href="https://claude.ai/chat/b0b74dd4-0b8b-4f10-a763-82b8d8093048#">Report an Issue</a></li>
<li><a href="https://claude.ai/chat/b0b74dd4-0b8b-4f10-a763-82b8d8093048#">Contribute to Documentation</a></li>
</ul>
<hr>
<p><a href="https://claude.ai/chat/Home">← Back to Home</a> | <a href="https://claude.ai/chat/Engine-Developer-Hub">Engine Developer Hub →</a> | <a href="https://claude.ai/chat/CQL-User-Hub">CQL User Hub →</a></p>
<h2>Quick Reference</h2>
<h3>Essential Links</h3>

Resource | What You'll Find
-- | --
CQL Specification | Official language specification and reference
Formatting & Usage Wiki | Best practices, conventions, and community guidance
Cooking with CQL | 90+ tutorial sessions with recordings and Q&A
Example Measures | Published CMS eCQMs with validated CQL
VS Code CQL Plugin | Setup and usage guide for your authoring tool


<hr>
<h2>Data Model Resources</h2>
<p>Choose your data model and follow the corresponding patterns:</p>
<h3>FHIR (Recommended for new measures)</h3>
<ul>
<li><strong><a href="https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/wiki/Authoring-Patterns-QICore-v6.0.0">QI-Core 6.0.0 Patterns</a></strong></li>
<li><strong><a href="https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/wiki/Authoring-Patterns---QICore-v5.0.0">QI-Core 5.0.0 Patterns</a></strong></li>
<li><strong><a href="http://hl7.org/fhir/uv/cql/">Using CQL with FHIR IG</a></strong></li>
</ul>
<h3>QDM (Existing measures)</h3>
<ul>
<li><strong><a href="https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/wiki/QDM-Related-Formatting-Conventions">QDM Authoring Patterns</a></strong></li>
<li><strong><a href="https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/wiki/Example-Measures#qdm-example-measures">QDM-based Measures</a></strong></li>
</ul>
<hr>
<h2>Learning Paths</h2>
<h3>Beginner Track</h3>
<ol>
<li><a href="https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/wiki/Cooking-with-CQL-Examples">Session 63: Beginning CQL</a></li>
<li><a href="https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/wiki/Cooking-with-CQL-Examples">Session 71: Operators and Functions</a></li>
<li><a href="https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/wiki/Cooking-with-CQL-Examples">Session 72: Deep Dive - Queries</a></li>
<li><a href="https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/wiki/Cooking-with-CQL-Examples">Session 70: Authoring Patterns</a></li>
</ol>
<h3>FHIR Track</h3>
<ul>
<li><a href="https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/wiki/Cooking-with-CQL-Examples">Session 76: Accessing Encounters and Medications</a></li>
<li><a href="https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/wiki/Cooking-with-CQL-Examples">Session 79: FHIRHelpers Review</a></li>
<li><a href="https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/wiki/Cooking-with-CQL-Examples">Session 88: Using CQL With FHIR</a></li>
</ul>
<h3>Advanced Topics</h3>
<ul>
<li><a href="https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/wiki/Cooking-with-CQL-Examples">Session 81: Aggregate Functions</a></li>
<li><a href="https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/wiki/Cooking-with-CQL-Examples">Session 86: Deep Dive on Stratifiers</a></li>
<li><a href="https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/wiki/Cooking-with-CQL-Examples">Session 67: Negation in QI-Core</a></li>
</ul>
<hr>
<h2>Common Questions</h2>
<p>Find answers in the <a href="https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/wiki/Cooking-with-CQL-Q&amp;A-Index---All-Categories">Cooking with CQL Q&amp;A Index</a>:</p>
<ul>
<li><strong>Getting Started</strong> - Setup, basics, first measures</li>
<li><strong>Measure Logic</strong> - Population criteria, stratification, timing</li>
<li><strong>Queries in CQL</strong> - Filtering, sorting, relationships</li>
<li><strong>Using FHIR</strong> - Resources, references, profiles</li>
<li><strong>Using QDM</strong> - Data elements, timing, attributes</li>
<li><strong>Terminology</strong> - Value sets, direct reference codes</li>
</ul>
<hr>
<h2>Community &amp; Support</h2>
<ul>
<li><strong>Real-time chat:</strong> <a href="https://chat.fhir.org/#narrow/stream/179220-cql">CQL Stream on chat.fhir.org</a></li>
<li><strong>Email support:</strong> <a href="mailto:ecqi@lantanagroup.com">ecqi@lantanagroup.com</a></li>
<li><strong>GitHub issues:</strong> <a href="https://github.com/cqframework/clinical_quality_language/issues">CQL Translator Issues</a></li>
<li><strong>Monthly webinars:</strong> <a href="https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/wiki/Cooking-with-CQL-Examples">Cooking with CQL</a> (2nd Thursday each month)</li>
</ul>
<hr>
<p><a href="https://claude.ai/chat/Home">← Back to Home</a> | <a href="https://claude.ai/chat/Engine-Developer-Hub">Engine Developer Hub →</a> | <a href="https://claude.ai/chat/CQL-User-Hub">CQL User Hub →</a></p></body></html><!--EndFragment-->
</body>
</html># 📊 Measure Developer Hub

Welcome to the Measure Developer community! This section is designed for those authoring quality measures, clinical decision support logic, and other CQL-based artifacts.

---

## Getting Started

### New to CQL?

CQL is designed to be human-readable. If you can read and understand clinical guidelines, you can learn CQL.

**Your roadmap:**

1. **Set up your tools**
   - Install [[VS Code](https://code.visualstudio.com/)](https://code.visualstudio.com/)
   - Add the [[CQL Plugin](https://github.com/cqframework/vscode-cql/wiki/User-Guide)](https://github.com/cqframework/vscode-cql/wiki/User-Guide)
   - Optional: Access [[MADiE](https://madie.cms.gov/)](https://madie.cms.gov/) for CMS measure development

2. **Learn the basics**
   - Watch: [[Cooking with CQL Session 63 - Beginning CQL](https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/wiki/Cooking-with-CQL-Examples)](https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/wiki/Cooking-with-CQL-Examples)
   - Read: [[CQL Specification](https://cql.hl7.org/)](https://cql.hl7.org/) - Start with Chapter 2 (Language Basics)
   - Reference: [[CQL Cheat Sheet](https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/blob/master/Source/CheatSheet/CQL%20Cheat%20Sheet.pdf)](https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/blob/master/Source/CheatSheet/CQL%20Cheat%20Sheet.pdf)

3. **Study examples**
   - Browse [[Example Measures](https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/wiki/Example-Measures)](https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/wiki/Example-Measures)
   - Review [[Current eCQMs](https://ecqi.healthit.gov/ecqms)](https://ecqi.healthit.gov/ecqms)
   - Find a measure similar to yours and study its logic

4. **Follow conventions**
   - Apply [[Formatting Conventions](https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/wiki/Formatting-Conventions)](https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/wiki/Formatting-Conventions)
   - Use [[Authoring Patterns](https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/wiki/Authoring-Patterns)](https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/wiki/Authoring-Patterns) for your data model

5. **Get help**
   - Ask questions on [[chat.fhir.org #cql](https://chat.fhir.org/#narrow/stream/179220-cql)](https://chat.fhir.org/#narrow/stream/179220-cql)
   - Search [[Cooking with CQL Q&A](https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/wiki/Cooking-with-CQL-Q&A-Index---All-Categories)](https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/wiki/Cooking-with-CQL-Q&A-Index---All-Categories)
   - Email [[eCQI Support](mailto:ecqi@lantanagroup.com)](mailto:ecqi@lantanagroup.com)

---

### Your First CQL Library

Here's a simple CQL library structure to get started:

```cql
library MyFirstMeasure version '1.0.0'

using FHIR version '4.0.1'

include FHIRHelpers version '4.0.1'

valueset "Diabetes": 'http://cts.nlm.nih.gov/fhir/ValueSet/2.16.840.1.113883.3.464.1003.103.12.1001'

define "Measurement Period":
  Interval[@2024-01-01, @2024-12-31]

define "Patient Has Diabetes":
  exists (
    [Condition: "Diabetes"] C
      where C.clinicalStatus ~ "active"
  )
```

**Next:** Study the [[Authoring Patterns](https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/wiki/Authoring-Patterns)](https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/wiki/Authoring-Patterns) for more examples.

---

---

## Core Topics

### 📝 Language Specification
Complete reference for CQL syntax, operators, and functions.
- [[Data Types](https://claude.ai/chat/b0b74dd4-0b8b-4f10-a763-82b8d8093048#)](#)
- [[Operators and Functions](https://claude.ai/chat/b0b74dd4-0b8b-4f10-a763-82b8d8093048#)](#)
- [[Libraries and Dependencies](https://claude.ai/chat/b0b74dd4-0b8b-4f10-a763-82b8d8093048#)](#)
- [[Terminology Integration](https://claude.ai/chat/b0b74dd4-0b8b-4f10-a763-82b8d8093048#)](#)

### ✍️ Authoring Guidelines
Best practices for writing clear, maintainable CQL.
- [[Naming Conventions](https://claude.ai/chat/b0b74dd4-0b8b-4f10-a763-82b8d8093048#)](#)
- [[Code Organization](https://claude.ai/chat/b0b74dd4-0b8b-4f10-a763-82b8d8093048#)](#)
- [[Documentation Standards](https://claude.ai/chat/b0b74dd4-0b8b-4f10-a763-82b8d8093048#)](#)
- [[Performance Considerations](https://claude.ai/chat/b0b74dd4-0b8b-4f10-a763-82b8d8093048#)](#)

### 📐 Measure Development Patterns
Common patterns and approaches for quality measure development.
- [[Population Criteria](https://claude.ai/chat/b0b74dd4-0b8b-4f10-a763-82b8d8093048#)](#)
- [[Stratification](https://claude.ai/chat/b0b74dd4-0b8b-4f10-a763-82b8d8093048#)](#)
- [[Risk Adjustment](https://claude.ai/chat/b0b74dd4-0b8b-4f10-a763-82b8d8093048#)](#)
- [[Episode-of-Care Measures](https://claude.ai/chat/b0b74dd4-0b8b-4f10-a763-82b8d8093048#)](#)

### 🧪 Testing & Validation
Tools and approaches for validating your CQL.
- [[Unit Testing](https://claude.ai/chat/b0b74dd4-0b8b-4f10-a763-82b8d8093048#)](#)
- [[Test Case Development](https://claude.ai/chat/b0b74dd4-0b8b-4f10-a763-82b8d8093048#)](#)
- [[Validation Tools](https://claude.ai/chat/b0b74dd4-0b8b-4f10-a763-82b8d8093048#)](#)
- [[Common Pitfalls](https://claude.ai/chat/b0b74dd4-0b8b-4f10-a763-82b8d8093048#)](#)

---

## Advanced Topics
- [[Performance Optimization](https://claude.ai/chat/b0b74dd4-0b8b-4f10-a763-82b8d8093048#)](#)
- [[Complex Clinical Logic](https://claude.ai/chat/b0b74dd4-0b8b-4f10-a763-82b8d8093048#)](#)
- [[Multi-Source Data Integration](https://claude.ai/chat/b0b74dd4-0b8b-4f10-a763-82b8d8093048#)](#)
- [[Version Management](https://claude.ai/chat/b0b74dd4-0b8b-4f10-a763-82b8d8093048#)](#)

---

## Community & Support
- [[Discussion Forum](https://claude.ai/chat/b0b74dd4-0b8b-4f10-a763-82b8d8093048#)](#)
- [[Office Hours](https://claude.ai/chat/b0b74dd4-0b8b-4f10-a763-82b8d8093048#)](#)
- [[Report an Issue](https://claude.ai/chat/b0b74dd4-0b8b-4f10-a763-82b8d8093048#)](#)
- [[Contribute to Documentation](https://claude.ai/chat/b0b74dd4-0b8b-4f10-a763-82b8d8093048#)](#)

---

[[← Back to Home](https://claude.ai/chat/Home)](Home) | [[Engine Developer Hub →](https://claude.ai/chat/Engine-Developer-Hub)](Engine-Developer-Hub) | [[CQL User Hub →](https://claude.ai/chat/CQL-User-Hub)](CQL-User-Hub)
## Quick Reference

### Essential Links

| Resource | What You'll Find |
|:---|:---|
| **[[CQL Specification](https://cql.hl7.org/)](https://cql.hl7.org/)** | Official language specification and reference |
| **[[Formatting & Usage Wiki](https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/wiki)](https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/wiki)** | Best practices, conventions, and community guidance |
| **[[Cooking with CQL](https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/wiki/Cooking-with-CQL-Examples)](https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/wiki/Cooking-with-CQL-Examples)** | 90+ tutorial sessions with recordings and Q&A |
| **[[Example Measures](https://ecqi.healthit.gov/ecqms)](https://ecqi.healthit.gov/ecqms)** | Published CMS eCQMs with validated CQL |
| **[[VS Code CQL Plugin](https://github.com/cqframework/vscode-cql/wiki/User-Guide)](https://github.com/cqframework/vscode-cql/wiki/User-Guide)** | Setup and usage guide for your authoring tool |

---

## Data Model Resources

Choose your data model and follow the corresponding patterns:

### FHIR (Recommended for new measures)
- **[[QI-Core 6.0.0 Patterns](https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/wiki/Authoring-Patterns-QICore-v6.0.0)](https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/wiki/Authoring-Patterns-QICore-v6.0.0)**
- **[[QI-Core 5.0.0 Patterns](https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/wiki/Authoring-Patterns---QICore-v5.0.0)](https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/wiki/Authoring-Patterns---QICore-v5.0.0)**
- **[[Using CQL with FHIR IG](http://hl7.org/fhir/uv/cql/)](http://hl7.org/fhir/uv/cql/)**

### QDM (Existing measures)
- **[[QDM Authoring Patterns](https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/wiki/QDM-Related-Formatting-Conventions)](https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/wiki/QDM-Related-Formatting-Conventions)**
- **[[QDM-based Measures](https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/wiki/Example-Measures#qdm-example-measures)](https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/wiki/Example-Measures#qdm-example-measures)**

---

## Learning Paths

### Beginner Track
1. [[Session 63: Beginning CQL](https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/wiki/Cooking-with-CQL-Examples)](https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/wiki/Cooking-with-CQL-Examples)
2. [[Session 71: Operators and Functions](https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/wiki/Cooking-with-CQL-Examples)](https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/wiki/Cooking-with-CQL-Examples)
3. [[Session 72: Deep Dive - Queries](https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/wiki/Cooking-with-CQL-Examples)](https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/wiki/Cooking-with-CQL-Examples)
4. [[Session 70: Authoring Patterns](https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/wiki/Cooking-with-CQL-Examples)](https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/wiki/Cooking-with-CQL-Examples)

### FHIR Track
- [[Session 76: Accessing Encounters and Medications](https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/wiki/Cooking-with-CQL-Examples)](https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/wiki/Cooking-with-CQL-Examples)
- [[Session 79: FHIRHelpers Review](https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/wiki/Cooking-with-CQL-Examples)](https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/wiki/Cooking-with-CQL-Examples)
- [[Session 88: Using CQL With FHIR](https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/wiki/Cooking-with-CQL-Examples)](https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/wiki/Cooking-with-CQL-Examples)

### Advanced Topics
- [[Session 81: Aggregate Functions](https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/wiki/Cooking-with-CQL-Examples)](https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/wiki/Cooking-with-CQL-Examples)
- [[Session 86: Deep Dive on Stratifiers](https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/wiki/Cooking-with-CQL-Examples)](https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/wiki/Cooking-with-CQL-Examples)
- [[Session 67: Negation in QI-Core](https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/wiki/Cooking-with-CQL-Examples)](https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/wiki/Cooking-with-CQL-Examples)

---

## Common Questions

Find answers in the [[Cooking with CQL Q&A Index](https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/wiki/Cooking-with-CQL-Q&A-Index---All-Categories)](https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/wiki/Cooking-with-CQL-Q&A-Index---All-Categories):

- **Getting Started** - Setup, basics, first measures
- **Measure Logic** - Population criteria, stratification, timing
- **Queries in CQL** - Filtering, sorting, relationships
- **Using FHIR** - Resources, references, profiles
- **Using QDM** - Data elements, timing, attributes
- **Terminology** - Value sets, direct reference codes

---

## Community & Support

- **Real-time chat:** [[CQL Stream on chat.fhir.org](https://chat.fhir.org/#narrow/stream/179220-cql)](https://chat.fhir.org/#narrow/stream/179220-cql)
- **Email support:** [[ecqi@lantanagroup.com](mailto:ecqi@lantanagroup.com)](mailto:ecqi@lantanagroup.com)
- **GitHub issues:** [[CQL Translator Issues](https://github.com/cqframework/clinical_quality_language/issues)](https://github.com/cqframework/clinical_quality_language/issues)
- **Monthly webinars:** [[Cooking with CQL](https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/wiki/Cooking-with-CQL-Examples)](https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/wiki/Cooking-with-CQL-Examples) (2nd Thursday each month)

---

[[← Back to Home](https://claude.ai/chat/Home)](Home) | [[Engine Developer Hub →](https://claude.ai/chat/Engine-Developer-Hub)](Engine-Developer-Hub) | [[CQL User Hub →](https://claude.ai/chat/CQL-User-Hub)](CQL-User-Hub)