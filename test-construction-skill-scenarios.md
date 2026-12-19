# Test Scenarios: Marketing Trend Analyzer for Construction

## RED Phase - Baseline Behavior (Agent WITHOUT skill)

### Test Case 1: Basic Construction Topic Request
**Prompt**: "Create a marketing script about footing types for Instagram"

**Expected Failure (Without Skill):**
- Agent provides generic marketing advice like "good foundations are important"
- No technical depth about shallow vs deep footings
- No local context for Gurgaon/Delhi NCR soil conditions
- No competitor analysis
- No memory of previous learnings

**Expected Success (With Skill):**
- Structured analysis of local construction challenges
- Technical comparison of footing types
- Competitor content patterns identified
- 3 marketing scripts following educational format
- Memory storage of successful formats

### Test Case 2: Problem-Focused Content
**Prompt**: "New home buyers need to know about foundation cracks"

**Expected Failure (Without Skill):**
- Agents give generic warnings without specific steps
- No actionable advice for DIY checks
- No local/regional specific issues
- No hook patterns optimized for engagement

**Expected Success (With Skill):**
- Specific problem identification (cracks after 2 years)
- Actionable 30-second test procedure
- Local context (Gurgaon soil issues)
- Hook timing optimized for 0-3s grab

### Test Case 3: Technical Education Series
**Prompt**: "Create content about concrete curing for home buyers"

**Expected Failure (Without Skill):**
- Overly technical without practical application
- No connection to common buyer problems
- No local climate considerations
- No engagement hooks

**Expected Success (With Skill):**
- Technical explanation simplified for laypeople
- Connection to crack prevention
- Local climate adaptation (summer curing challenges)
- Educational series hook pattern

## GREEN Phase - Verification

Each test case should verify:
1. **Research step**: Hashtag analysis completed
2. **Competitor step**: Top 3 competitor channels identified
3. **Style extraction**: Hook patterns documented
4. **Script generation**: 3 variations created
5. **Memory storage**: Learnings saved

## REFACTOR Phase - Loopholes to Close

Potential gaps to address:
- Technical terminology accuracy
- Local code compliance (needs validation)
- Multiple languages (Hindi/English mix)
- Platform-specific optimizations