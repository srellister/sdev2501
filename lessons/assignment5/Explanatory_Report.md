# Explanatory Analytics Report: Development Permit Activity in Edmonton

**Prepared For:** Urban Planning & Development Opeations Lead, City of Edmonton
**Prepared By:** Robert Elliott (SDEV2501 - Data Science and Data Visualization)
**Date:** December 4, 2026

---

## 1. Executive Question and Target Audience

- **Research Question:** How does Edmonton's development permit activity differ across permit types, neignbourhood classifications, and years. Specifically where are minor versus major/combo permits concentrated to inform review workflows and staffing priorities?
- **Target Audience:** This report is written for an **Urban Planning & Development Operations Lead** overseeing the permit intake, review queues, and resource allocation across the city permit review department.

---

## 2. Dataset and Minimal Preparation Adjustments

The analysis uses the City of Edmonton Open Data Portal's **Development Permits** dataset (`Development_Permits_20261106.csv`, 121,186 records across 19 fields). Only light cleaning was performed to make the dataset usable in Python:

1. Stripped leading and trailing whitespace from column headers.
2. Parsed `Permit Date` safely into datetime values (`pd.to_datetime(..., errors='coerce')`), coercing unpopulated or invalid strings to `NaT`.
3. Extracted `Permit_Year` from valid parsed dates.
4. Filtered missing or out-of-range values solely within specific visual slices while keeping the underlying dataset intact.

---

## 3. Key Visual Findings and Narrative

### 3.1 Permit Volume Concentration by Category

![alt text](figure-1.png)

_Figure 1: Top permit types by records, highlighting Minor Development Permits._

**Finding and Operational Relevance:**
Minor Development Permits make up for over half of all permit records(61,763 records, or roughly 51.0% in the source export), greatly exceeding Major Development Permits (23,303) and House Combo Permits (12,392). For operations leadership, this confirms that high-volume, lower-complexity applications drive a substantial share of intake volume and benefit most from standardized checklists and clear self-service guidance.

---

### 3.2 Permit Mix across Neighbourhood Classifications

![alt text](figure-2.png)

_Figure 2: Proportional mix of minor, major, and house combo permits across neighbourhood classification._

Comparing permit composition across major neighbourhood classifications (_Redeveloping_, _Developing_, _Mature_, and _River Valley_) shows how review demands are spread across urban contexts. Normalizing the classificationsto 100% makes the relative split between the routine minor permits and multi-step major or house combo permits clearly visible, helping leadership align any specialized reviewer capacity with neighbourhood growth and infill demands.

---

### 3.3 Multi-Year Permit Volume Trends

![alt text](figure-3.png)

#Figure 3: Annual count of development permits with valid dates.\*

** Finda and Operational Relevance:**
Plotting annucal counts across valid permit years illustrates a multi-year shift in recorded permitting demand rather than a static workload. Tracking multi-year trajectories alongside peak periods supports flexible staffing capacity and avoids annual budget allocation based on a single year's volume.

---

- **Main Takeaway:** Edmonton's permitting workload is concentrated in Minor Development Permits. While the relative mix of minor compared to major/combo permits varies across neighbourhood classifications and shifts across the years.
- **Recommendations:**
  1. **Protect Routing Throughput:** Maintain optimized review pathways and clear checklists for applicants for Minor Development Permis, which represent over half of total intake volume.
  2. **Align Specialized Review Capacity:\*** Match technical review resources to neighbourhood growth agaist development profiles where major and combo applications cluster.
  3. **Use Mult-Year Baselines:** Evaluate multi-year permit trends alongside records with unpopulated date fields before adjusting annual staffing budgets.

---

## 5. Limitations and Responsible Visual Communication

- **Dataset and Analytical Limitations:** Some records contain missing `Permit Date` or `Neighbourhood Classification` entries, and each row represents a permit application not a completed construction project or a dollar construction value. Consequently, annual trends reflect valid dataed records only, and permit counts cannot be interpreted directly as total capital investment or final build completion.
- **Responsible Visualization Design:** In **Figure 1**, horizontal bars start cleanly at a zero baseline with a direct count and percentage labels so relative differences are not visually exaggerated. In **Figure 2**, categories are normalized to 100% shares so smaller neighbourhood classifications are compared fairly on composition rather than masked by raw totals.

---

## 6. References

- City of Edmonton Open Data Portal. _Development Permits_ (Dataset Id: `2ccn-pwtu`; file: `Development_Permits_20261106.csv` downloaded 2026-11-06). https://data.edmonton.ca/Urban-Planning-Economy/Development-Permits/2ccn-pwtu
- Python Software Foundation and Contributors: `pandas`, `numpy`, and `matplotlib` libraries.
