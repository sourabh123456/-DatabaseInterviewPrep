# -DatabaseInterviewPrep
 DatabaseInterviewPrep
**Q1. How to check Complex Query or Db Performance ? **


🧠 SQL Server Complex Query Optimization Cheat Sheet

⚙️ Performance Best Practices
1. Analyze Execution Plan
• 	Use Actual Execution Plan in SSMS () to identify bottlenecks.
• 	Watch for expensive operations like Table Scans, Hash Joins, and Sorts.
2. Index Strategically
• 	Create covering indexes for frequently used queries.
• 	Use included columns to avoid key lookups.
• 	Avoid over-indexing to prevent slow .

3. Avoid SELECT *
• 	Fetch only required columns to reduce I/O and memory usage.
4. Rewrite Subqueries as JOINs
• 	JOINs are often more efficient than nested subqueries.

5. Filter Early
• 	Apply  clauses before , , or  to reduce row count early.
6. Break Down Complex Logic
• 	Use temporary tables or CTEs to simplify and isolate logic.
• 	Improves readability and helps SQL Server generate better plans.
7. Watch Out for OR Clauses
• 	 across multiple columns can prevent index usage.
• 	Consider splitting into  queries or using indexed computed columns.
8. Use Query Hints Sparingly
• 	 avoids parameter sniffing.
• 	Use hints like ,  only after profiling.
9. Update Statistics & Rebuild Indexes
• 	Outdated stats lead to poor execution plans.
• 	Use  and .

🧪 Bonus Tips
• 	✅ Use TRY-CATCH blocks for robust error handling.
• 	📊 Use SQL Profiler or Execution Plans to identify performance bottlenecks.
• 	🧼 Clean up unused temp tables and variables.
• 	🔍 Regularly review and refactor long procedures into modular components.

 
