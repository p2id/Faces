# Performance Budgets

- Initial route JavaScript: ≤170 KB compressed.
- Initial route CSS: ≤45 KB compressed.
- Critical fonts: ≤2 files and ≤120 KB total.
- First Contentful Paint: ≤1.8s.
- Largest Contentful Paint: ≤2.5s.
- Interaction to Next Paint: ≤200ms.
- Cumulative Layout Shift: ≤0.1.
- Primary action usable: ≤3s on representative mobile conditions.
- Above-fold image payload: ≤250 KB.
- Above-fold requests: ≤30, excluding required platform requests.
- Reserve dimensions for media and asynchronous content.
- Lazy-load noncritical media and below-fold regions.
- Virtualize lists exceeding 100 visible records.
- Use skeletons for expected waits over 300ms and recovery messaging after 2s.
- Check bundle size, Web Vitals, long tasks, failed loads, and accessibility regressions before release.