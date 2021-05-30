This is a quick table for comparing between LibertyBans, AdvancedBan, and LiteBans.

**NB: Tables and graphs do not tell the full picture!** To really understand what's going on here, read the detailed and explanatory 
comparisons. You can find these on the sidebar at the left. For each plugin here, there is a detailed comparison between LibertyBans and the plugin.

### Table

| Plugin       | Java Requirement | Database Support               | Connection Pool*  | Exempt Permissions
| ------------ | ---------------- | ------------------------------ | ----------------- | -------------------
| LibertyBans  | 11+              | HSQLDB (local), MariaDB/MySQL  | <img src="https://mpng.subpng.com/20180326/gjw/kisspng-check-mark-logo-villa-check-5ab8d24348ccc2.2265467415220618912982.jpg" alt="Yes" width="30" height="30"> | <img src="https://mpng.subpng.com/20180314/xoq/kisspng-red-check-mark-clip-art-green-checkmark-5aa8e568c39c26.8922000315210182168012.jpg" alt="No" width="30" height="30">
| AdvancedBan  | 8+               | HSQLDB (local), MariaDB/MySQL  | <img src="https://mpng.subpng.com/20180314/xoq/kisspng-red-check-mark-clip-art-green-checkmark-5aa8e568c39c26.8922000315210182168012.jpg" alt="No" width="30" height="30"> | <img src="https://mpng.subpng.com/20180326/gjw/kisspng-check-mark-logo-villa-check-5ab8d24348ccc2.2265467415220618912982.jpg" alt="Yes" width="30" height="30">
| LiteBans     | 8+               | H2 (local), MariaDB/MySQL, PostgreSQL, SQLite (discouraged) | <img src="https://mpng.subpng.com/20180203/klw/kisspng-question-mark-clip-art-question-mark-graphic-5a75d21ba61f60.2092809715176709396805.jpg" alt="Unclear" width="30" height="30"> | <img src="https://mpng.subpng.com/20180326/gjw/kisspng-check-mark-logo-villa-check-5ab8d24348ccc2.2265467415220618912982.jpg" alt="Yes" width="30" height="30">

`*` Includes whether the plugin has a connection pool *and* takes advantage of it. For example, AdvancedBan has a connection pool, but in practice, can only use 1 connection at a time, which is effectively the same as not using a connection pool.

Legend:

<img src="https://mpng.subpng.com/20180326/gjw/kisspng-check-mark-logo-villa-check-5ab8d24348ccc2.2265467415220618912982.jpg" alt="Yes" width="30" height="30"> – Yes

<img src="https://mpng.subpng.com/20180314/xoq/kisspng-red-check-mark-clip-art-green-checkmark-5aa8e568c39c26.8922000315210182168012.jpg" alt="No" width="30" height="30"> – No

<img src="https://mpng.subpng.com/20180203/klw/kisspng-question-mark-clip-art-question-mark-graphic-5a75d21ba61f60.2092809715176709396805.jpg" alt="Unclear" width="30" height="30"> - Unknown, likely because the plugin is closed-source.
