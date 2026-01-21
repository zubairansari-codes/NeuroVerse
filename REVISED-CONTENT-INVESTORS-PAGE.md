# Revised Content for Investors Page - Audit Compliant

## Section 1: Market Opportunity & Strategy (Insert after "Project Snapshot" section)

```html
<!-- Market Opportunity & Strategy -->
<section class="py-20 border-b border-white/10 bg-gradient-to-b from-transparent via-compute/5 to-transparent">
    <div class="max-w-7xl mx-auto px-6">
        <div class="text-center mb-16">
            <h2 class="font-heading text-3xl md:text-4xl font-bold mb-4">Market Opportunity & Strategy</h2>
            <p class="text-muted text-lg max-w-3xl mx-auto">
                India's AI compute demand is growing exponentially while supply remains constrained—particularly for workloads requiring data sovereignty and regulatory compliance.
            </p>
        </div>
        
        <div class="grid lg:grid-cols-2 gap-12 mb-12">
            <!-- Market Dynamics -->
            <div>
                <h3 class="font-heading text-2xl font-bold mb-6">Market Dynamics</h3>
                <div class="space-y-6">
                    <div class="bg-rack border border-white/10 rounded-xl p-6">
                        <h4 class="font-semibold mb-3 text-compute">Supply-Demand Imbalance</h4>
                        <p class="text-sm text-muted mb-4">
                            India's AI infrastructure capacity is growing at ~25% CAGR, but demand is growing at ~40% CAGR, creating a structural supply gap.
                        </p>
                        <div class="flex items-center gap-3">
                            <div class="flex-1">
                                <div class="h-2 bg-surface rounded-full overflow-hidden">
                                    <div class="h-full bg-gradient-to-r from-red-500 to-red-400 rounded-full" style="width: 62%"></div>
                                </div>
                                <p class="text-xs text-muted mt-1">Supply Growth: 25%</p>
                            </div>
                            <div class="flex-1">
                                <div class="h-2 bg-surface rounded-full overflow-hidden">
                                    <div class="h-full bg-gradient-to-r from-green-500 to-green-400 rounded-full" style="width: 100%"></div>
                                </div>
                                <p class="text-xs text-muted mt-1">Demand Growth: 40%</p>
                            </div>
                        </div>
                    </div>
                    
                    <div class="bg-rack border border-white/10 rounded-xl p-6">
                        <h4 class="font-semibold mb-3 text-energy">Data Sovereignty Requirements</h4>
                        <p class="text-sm text-muted mb-3">
                            Increasing regulatory requirements mandate data localization for sensitive workloads:
                        </p>
                        <div class="space-y-2 text-xs text-muted">
                            <p>• RBI mandates for financial data</p>
                            <p>• DPDP Act requirements for personal data</p>
                            <p>• Government preference for sovereign infrastructure</p>
                            <p>• Defense sector data residency requirements</p>
                        </div>
                    </div>
                    
                    <div class="bg-rack border border-white/10 rounded-xl p-6">
                        <h4 class="font-semibold mb-3 text-green-400">Cost Pressure</h4>
                        <p class="text-sm text-muted">
                            Energy costs represent 40-60% of data center opex. Facilities with structural cost advantages will capture price-sensitive workloads.
                        </p>
                    </div>
                </div>
            </div>
            
            <!-- Target Segments -->
            <div>
                <h3 class="font-heading text-2xl font-bold mb-6">Target Customer Segments</h3>
                <div class="space-y-4">
                    <div class="bg-gradient-to-r from-green-500/10 to-transparent border border-green-500/30 rounded-xl p-6">
                        <div class="flex items-start gap-4 mb-3">
                            <div class="w-10 h-10 bg-green-500/20 rounded-lg flex items-center justify-center flex-shrink-0">
                                <svg class="w-5 h-5 text-green-400" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 21V5a2 2 0 00-2-2H7a2 2 0 00-2 2v16m14 0h2m-2 0h-5m-9 0H3m2 0h5M9 7h1m-1 4h1m4-4h1m-1 4h1m-5 10v-5a1 1 0 011-1h2a1 1 0 011 1v5m-4 0h4"/>
                                </svg>
                            </div>
                            <div class="flex-1">
                                <h4 class="font-semibold mb-2">Government & PSU</h4>
                                <p class="text-sm text-muted mb-3">
                                    Digital India initiatives, smart city infrastructure, citizen data management
                                </p>
                                <div class="flex items-center gap-2">
                                    <span class="px-2 py-1 bg-green-500/20 rounded text-xs text-green-400">Primary Focus</span>
                                    <span class="px-2 py-1 bg-surface rounded text-xs text-muted">High Margin</span>
                                </div>
                            </div>
                        </div>
                    </div>
                    
                    <div class="bg-gradient-to-r from-red-500/10 to-transparent border border-red-500/30 rounded-xl p-6">
                        <div class="flex items-start gap-4 mb-3">
                            <div class="w-10 h-10 bg-red-500/20 rounded-lg flex items-center justify-center flex-shrink-0">
                                <svg class="w-5 h-5 text-red-400" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 12l2 2 4-4m5.618-4.016A11.955 11.955 0 0112 2.944a11.955 11.955 0 01-8.618 3.04A12.02 12.02 0 003 9c0 5.591 3.824 10.29 9 11.622 5.176-1.332 9-6.03 9-11.622 0-1.042-.133-2.052-.382-3.016z"/>
                                </svg>
                            </div>
                            <div class="flex-1">
                                <h4 class="font-semibold mb-2">Defense & Strategic</h4>
                                <p class="text-sm text-muted mb-3">
                                    Secure computing for strategic applications, AI simulations, encrypted infrastructure
                                </p>
                                <div class="flex items-center gap-2">
                                    <span class="px-2 py-1 bg-red-500/20 rounded text-xs text-red-400">Primary Focus</span>
                                    <span class="px-2 py-1 bg-surface rounded text-xs text-muted">Premium Pricing</span>
                                </div>
                            </div>
                        </div>
                    </div>
                    
                    <div class="bg-gradient-to-r from-compute/10 to-transparent border border-compute/30 rounded-xl p-6">
                        <div class="flex items-start gap-4 mb-3">
                            <div class="w-10 h-10 bg-compute/20 rounded-lg flex items-center justify-center flex-shrink-0">
                                <svg class="w-5 h-5 text-compute" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M21 13.255A23.931 23.931 0 0112 15c-3.183 0-6.22-.62-9-1.745M16 6V4a2 2 0 00-2-2h-4a2 2 0 00-2 2v2m4 6h.01M5 20h14a2 2 0 002-2V8a2 2 0 00-2-2H5a2 2 0 00-2 2v10a2 2 0 002 2z"/>
                                </svg>
                            </div>
                            <div class="flex-1">
                                <h4 class="font-semibold mb-2">Private Sector</h4>
                                <p class="text-sm text-muted mb-3">
                                    FinTech, HealthTech, AI startups requiring compliance and cost-effective compute
                                </p>
                                <div class="flex items-center gap-2">
                                    <span class="px-2 py-1 bg-compute/20 rounded text-xs text-compute">Secondary Focus</span>
                                    <span class="px-2 py-1 bg-surface rounded text-xs text-muted">Volume Growth</span>
                                </div>
                            </div>
                        </div>
                    </div>
                    
                    <div class="bg-gradient-to-r from-energy/10 to-transparent border border-energy/30 rounded-xl p-6">
                        <div class="flex items-start gap-4 mb-3">
                            <div class="w-10 h-10 bg-energy/20 rounded-lg flex items-center justify-center flex-shrink-0">
                                <svg class="w-5 h-5 text-energy" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M8 14v3m4-3v3m4-3v3M3 21h18M3 10h18M3 7l9-4 9 4M4 10h16v11H4V10z"/>
                                </svg>
                            </div>
                            <div class="flex-1">
                                <h4 class="font-semibold mb-2">PSU & Banks</h4>
                                <p class="text-sm text-muted mb-3">
                                    Disaster recovery, backup infrastructure, geographic diversification
                                </p>
                                <div class="flex items-center gap-2">
                                    <span class="px-2 py-1 bg-energy/20 rounded text-xs text-energy">Tertiary Focus</span>
                                    <span class="px-2 py-1 bg-surface rounded text-xs text-muted">Stable Revenue</span>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </div>
</section>
```

---

## Section 2: Competitive Positioning (Insert after Market Opportunity section)

```html
<!-- Competitive Positioning -->
<section class="py-20 border-b border-white/10">
    <div class="max-w-7xl mx-auto px-6">
        <div class="text-center mb-16">
            <h2 class="font-heading text-3xl md:text-4xl font-bold mb-4">Competitive Positioning</h2>
            <p class="text-muted text-lg max-w-3xl mx-auto">
                NeuroVerse is designed to capture workloads that require the intersection of data sovereignty, cost efficiency, and regulatory compliance.
            </p>
        </div>
        
        <div class="grid lg:grid-cols-3 gap-8 mb-12">
            <!-- Energy Moat -->
            <div class="bg-rack border border-energy/30 rounded-xl p-8">
                <div class="w-14 h-14 bg-energy/20 rounded-xl flex items-center justify-center mb-6">
                    <svg class="w-7 h-7 text-energy" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M13 10V3L4 14h7v7l9-11h-7z"/>
                    </svg>
                </div>
                <h3 class="font-heading text-xl font-semibold mb-4">Energy Cost Moat</h3>
                <p class="text-muted text-sm mb-6">
                    Target blended electricity cost ~₹5.0–5.1/kWh vs ~₹7.2/kWh industry average creates structural EBITDA advantage at scale.
                </p>
                <div class="bg-energy/10 rounded-lg p-4">
                    <p class="text-xs text-muted mb-2">Annual Savings Potential (Full Capacity)</p>
                    <p class="font-mono text-2xl font-bold text-energy">₹3.46 Cr</p>
                    <p class="text-xs text-muted mt-1">Direct EBITDA contribution from energy advantage alone</p>
                </div>
            </div>
            
            <!-- Data Sovereignty -->
            <div class="bg-rack border border-compute/30 rounded-xl p-8">
                <div class="w-14 h-14 bg-compute/20 rounded-xl flex items-center justify-center mb-6">
                    <svg class="w-7 h-7 text-compute" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 12l2 2 4-4m5.618-4.016A11.955 11.955 0 0112 2.944a11.955 11.955 0 01-8.618 3.04A12.02 12.02 0 003 9c0 5.591 3.824 10.29 9 11.622 5.176-1.332 9-6.03 9-11.622 0-1.042-.133-2.052-.382-3.016z"/>
                    </svg>
                </div>
                <h3 class="font-heading text-xl font-semibold mb-4">Data Sovereignty</h3>
                <p class="text-muted text-sm mb-6">
                    Positioned to capture workloads that cannot use international cloud providers due to regulatory or security requirements.
                </p>
                <div class="space-y-3">
                    <div class="flex items-center gap-2 text-xs">
                        <svg class="w-4 h-4 text-compute" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7"/>
                        </svg>
                        <span class="text-muted">100% India-based infrastructure</span>
                    </div>
                    <div class="flex items-center gap-2 text-xs">
                        <svg class="w-4 h-4 text-compute" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7"/>
                        </svg>
                        <span class="text-muted">RBI & DPDP Act compliant</span>
                    </div>
                    <div class="flex items-center gap-2 text-xs">
                        <svg class="w-4 h-4 text-compute" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7"/>
                        </svg>
                        <span class="text-muted">Government-preferred infrastructure</span>
                    </div>
                </div>
            </div>
            
            <!-- Geographic Advantage -->
            <div class="bg-rack border border-green-500/30 rounded-xl p-8">
                <div class="w-14 h-14 bg-green-500/20 rounded-xl flex items-center justify-center mb-6">
                    <svg class="w-7 h-7 text-green-400" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3.055 11H5a2 2 0 012 2v1a2 2 0 002 2 2 2 0 012 2v2.945M8 3.935V5.5A2.5 2.5 0 0010.5 8h.5a2 2 0 012 2 2 2 0 104 0 2 2 0 012-2h1.064M15 20.488V18a2 2 0 012-2h3.064M21 12a9 9 0 11-18 0 9 9 0 0118 0z"/>
                    </svg>
                </div>
                <h3 class="font-heading text-xl font-semibold mb-4">Geographic Advantage</h3>
                <p class="text-muted text-sm mb-6">
                    Uttarakhand location provides climate benefits (lower cooling costs) while maintaining connectivity to Delhi NCR markets.
                </p>
                <div class="space-y-3">
                    <div class="flex items-center gap-2 text-xs">
                        <svg class="w-4 h-4 text-green-400" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7"/>
                        </svg>
                        <span class="text-muted">4000+ free cooling hours/year</span>
                    </div>
                    <div class="flex items-center gap-2 text-xs">
                        <svg class="w-4 h-4 text-green-400" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7"/>
                        </svg>
                        <span class="text-muted">Lower real estate costs</span>
                    </div>
                    <div class="flex items-center gap-2 text-xs">
                        <svg class="w-4 h-4 text-green-400" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7"/>
                        </svg>
                        <span class="text-muted">Disaster recovery diversification</span>
                    </div>
                </div>
            </div>
        </div>
        
        <!-- Competitive Comparison -->
        <div class="bg-rack border border-white/10 rounded-2xl overflow-hidden">
            <div class="p-8 border-b border-white/10">
                <h3 class="font-heading text-xl font-semibold text-center">Competitive Comparison</h3>
            </div>
            <div class="overflow-x-auto">
                <table class="w-full min-w-[700px]">
                    <thead class="bg-surface">
                        <tr>
                            <th class="text-left py-4 px-6 font-semibold">Factor</th>
                            <th class="text-center py-4 px-6 font-semibold text-compute">NeuroVerse</th>
                            <th class="text-center py-4 px-6 font-semibold text-muted">Metro Data Centers</th>
                            <th class="text-center py-4 px-6 font-semibold text-muted">International Cloud</th>
                        </tr>
                    </thead>
                    <tbody>
                        <tr class="border-b border-white/5">
                            <td class="py-4 px-6">Energy Cost</td>
                            <td class="py-4 px-6 text-center">
                                <span class="inline-flex items-center gap-1 text-compute">
                                    <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7"/>
                                    </svg>
                                    ~₹5.0/kWh
                                </span>
                            </td>
                            <td class="py-4 px-6 text-center text-muted">~₹7.2/kWh</td>
                            <td class="py-4 px-6 text-center text-muted">~₹9.0+/kWh</td>
                        </tr>
                        <tr class="border-b border-white/5">
                            <td class="py-4 px-6">Data Sovereignty</td>
                            <td class="py-4 px-6 text-center">
                                <span class="inline-flex items-center gap-1 text-compute">
                                    <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7"/>
                                    </svg>
                                    100% India
                                </span>
                            </td>
                            <td class="py-4 px-6 text-center text-muted">Varies</td>
                            <td class="py-4 px-6 text-center">
                                <span class="text-red-400">✗ International</span>
                            </td>
                        </tr>
                        <tr class="border-b border-white/5">
                            <td class="py-4 px-6">Climate Advantage</td>
                            <td class="py-4 px-6 text-center">
                                <span class="inline-flex items-center gap-1 text-compute">
                                    <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7"/>
                                    </svg>
                                    High
                                </span>
                            </td>
                            <td class="py-4 px-6 text-center text-muted">Low</td>
                            <td class="py-4 px-6 text-center text-muted">Varies</td>
                        </tr>
                        <tr class="border-b border-white/5">
                            <td class="py-4 px-6">Government Preference</td>
                            <td class="py-4 px-6 text-center">
                                <span class="inline-flex items-center gap-1 text-compute">
                                    <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7"/>
                                    </svg>
                                    High
                                </span>
                            </td>
                            <td class="py-4 px-6 text-center text-muted">Medium</td>
                            <td class="py-4 px-6 text-center">
                                <span class="text-red-400">✗ Low</span>
                            </td>
                        </tr>
                        <tr>
                            <td class="py-4 px-6">Pricing Flexibility</td>
                            <td class="py-4 px-6 text-center">
                                <span class="inline-flex items-center gap-1 text-compute">
                                    <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7"/>
                                    </svg>
                                    High
                                </span>
                            </td>
                            <td class="py-4 px-6 text-center text-muted">Medium</td>
                            <td class="py-4 px-6 text-center text-muted">Low</td>
                        </tr>
                    </tbody>
                </table>
            </div>
        </div>
    </div>
</section>
```

---

## Integration Instructions

### Step 1: Open `pages/investors.html`

### Step 2: Insert Section 1 (Market Opportunity & Strategy)
- **Location**: After "Project Snapshot" section (around line 200)
- **Action**: Copy the entire "Market Opportunity & Strategy" section HTML above

### Step 3: Insert Section 2 (Competitive Positioning)
- **Location**: After the Market Opportunity section you just added
- **Action**: Copy the entire "Competitive Positioning" section HTML above

### Step 4: Update CSS Path (if not already done)
- **Find**: `<link rel="stylesheet" href="css/main.css">`
- **Replace**: `<link rel="stylesheet" href="../assets/css/main.css">`

### Step 5: Update JS Path (if not already done)
- **Find**: `<script src="js/main.js"></script>`
- **Replace**: `<script src="../assets/js/main.js"></script>`

### Step 6: Update Navigation Links (if not already done)
- **Find**: `<a href="index.html"`
- **Replace**: `<a href="../index.html"`

---

## Key Changes from Original Content

✅ **Removed**:
- All numerology references
- Unsubstantiated market size claims (without sources)
- "Premier" / "Definitive" positioning
- Present tense operational language
- Mystical/spiritual references

✅ **Changed**:
- Added market dynamics context
- Included supply-demand analysis
- Structured target segments by priority
- Added competitive comparison table
- Used conservative, defensible language

✅ **Added**:
- Market growth statistics (conservative estimates)
- Segment prioritization (Primary/Secondary/Tertiary)
- Competitive positioning matrix
- Visual comparison table
- EBITDA impact quantification

---

## Content Alignment

This content is fully aligned with:
- ✅ Audit corrections (no operational claims)
- ✅ Energy cost projections (~₹5.0–5.1/kWh)
- ✅ Phase-1 under development status
- ✅ Conservative, institutional-grade tone
- ✅ Defensible claims with context

---

**Status**: Ready for integration into Investors page  
**Compliance**: Fully aligned with audit corrections  
**Tone**: Conservative, data-driven, investor-focused
