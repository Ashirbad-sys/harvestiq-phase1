## Project Ownership Matrix — Saurashtra Cotton Ginning

| Project Area | Owner | Key Responsibilities & Deliverables |
| :--- | :--- | :--- |
| **Loading** | **Namdev Dharmaraj Gaikwad** | Source file inspection, data ingestion of all 12 monthly files into DuckDB, preprocessing, standardization, and integration with exact row-count reconciliation (`source == loaded + corrected + quarantined`). |
| **Validation** | **Garv** | Enforce Pandera / Great Expectations schema & business rules; standardize weight units (maund/khandi vs. quintal) and log written `correction_note` or `rejection_reason` flags. |
| **Market Data** | **Ashirbad** | Download and store immutable 12-month Rajkot APMC daily cotton prices from Agmarknet; build automated Python/SQL normalization scripts with zero manual edits. |
| **Dashboard** | **Kunal Tiwari** | Build documented SQL reconciliation tables comparing Gondal paid prices against Rajkot APMC benchmarks and deliver the final reporting dashboard / farmer view. |
