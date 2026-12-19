# Test Scenario: Marketing Trend Analyzer Skill

## Test Case 1: Basic Invocation

**Scenario**: Agent receives request to analyze "organic skincare brand"

### Expected Behavior WITHOUT skill:
- Agent provides generic marketing advice
- No structured competitor analysis
- No memory of discovered competitors

### Expected Behavior WITH skill:
1. Searches Instagram for hashtags like #organicSkincare, #cleanBeauty, #skincareRoutine
2. Analyzes top 5 reels for engagement patterns
3. Identifies 2-3 competitor channels
4. Generates 3 marketing scripts following the template
5. Stores findings in memory

## Test Case 2: Memory Integration

**Scenario**: Same client returns in 2 weeks asking about "vegan skincare"

### Expected Behavior WITH skill:
- Checks memory for previously identified competitors
- Compares new trend topics with stored ones
- Builds on previous analysis
- Updates competitor strategies (they may have evolved)

## Test Case 3: Platform-Specific Output

**Scenario**: User asks specifically for YouTube Shorts

### Expected Behavior WITH skill:
- Adjusts hook timing (YouTube Shorts attention span differs)
- Suggests vertical format considerations
- Recommends platform-specific CTAs
- Includes YouTube-specific audio trends