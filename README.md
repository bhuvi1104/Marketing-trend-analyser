# Marketing & Social Media Agent Toolkit

A comprehensive toolkit for automated marketing content creation targeting Instagram Reels and YouTube Shorts. Built for service-based businesses including construction, beauty products, spa services, fashion, and e-commerce.

## 📁 Project Structure

```
marketing-claude-repo/
├── README.md                          # This file
├── marketing-trend-analyzer.skill     # Main marketing skill
├── marketing_guy.agent               # Agent definition with model switching
├── marketing_guy.skill              # Claude Desktop skill version
├── .claude/
│   └── agents/
│       └── marketing_guy.agent      # Agent location for Claude Desktop
└── examples/
    └── sample-responses.md          # Example outputs
```

## 🚀 Quick Start

### Option 1: Using the Skill (Recommended)

1. Open Claude Desktop
2. Type `/marketing-guy "your niche topic"`
3. Example: `/marketing-guy "organic face cream"`

### Option 2: Using the Agent

1. Copy `marketing_guy.agent` to `~/.claude/agents/`
2. Restart Claude Desktop
3. Type `/marketing_guy "your niche topic"`

### Option 3: Manual Skill Loading

1. Open Claude Desktop settings
2. Navigate to Skills section
3. Upload `marketing-trend-analyzer.skill`
4. Use with: `/marketing-trend-analyzer "organic face cream"`

## 🎯 Usage Examples

### Beauty Products
```
/marketing-guy "organic face cream morning routine"
/marketing-guy "men's grooming products"
/marketing-guy "skincare tips for oily skin"
```

### Construction & Real Estate
```
/marketing-guy "Gurgaon construction foundation issues"
/marketing-guy "concrete curing techniques"
/marketing-guy "first-time home buyer problems"
```

### Fashion & Apparel
```
/marketing-guy "summer fashion trends 2024"
/marketing-guy "women's clothing styling tips"
/marketing-guy "men's casual wear essentials"
```

### Spa & Wellness
```
/marketing-guy "luxury spa packages"
/marketing-guy "self-care routine tips"
/marketing-guy "stress relief techniques"
```

### E-commerce Products
```
/marketing-guy "trending skincare products"
/marketing-guy "best-selling beauty items"
/marketing-guy "product launch campaign"
```

## 🔧 How It Works

### Model Strategy
The agent uses **Sonnet for research** and **Haiku for script generation** to optimize token usage:

1. **Research Phase (Sonnet)**
   - Analyzes trending hashtags
   - Identifies competitors
   - Researches top-performing content
   - Gathers engagement data

2. **Script Generation (Haiku)**
   - Creates concise, engaging scripts
   - Optimizes for 15-60 second videos
   - Generates multiple variations

### Content Formula
Every marketing script follows this proven structure:

```
[HOOK - 0-3s]: Grab attention immediately
[VALUE - 3-8s]: Deliver key message
[HOOK 2 - 8-12s]: Reinforce with proof/benefit
[CTA - final 2s]: Clear call-to-action
```

## 📊 Output Structure

Each request provides:

### Trending Insights
- Top 3 trending hashtags/keywords
- Successful content formats
- Common hook patterns
- Audio trends

### Competitor Analysis
- Verified competitor channels
- Their most successful format type
- Average engagement rates

### Marketing Scripts
- 3-5 complete scripts for each requested topic
- Platform-specific optimizations
- Local market considerations

### Suggested Actions
- Recommended posting times
- Hashtag bundles
- Content calendar suggestions

## 🌍 Domain Expertise

### Beauty & Skincare
- Before/after transformations
- Ingredient benefits and tutorials
- Routine optimization tips
- "Glow up" transitions

### Construction & Real Estate
- Technical educational content (footings, curing, waterproofing)
- Home buyer problems (cracks, dampness, drainage)
- Local soil and climate considerations
- ROI-focused messaging

### Fashion & Apparel
- Styling tips and outfit inspiration
- Trend forecasts and seasonal guides
- "3 ways to style X" formats
- Try-on hauls and fit guides

### Spa & Wellness
- Service benefits and relaxation techniques
- Self-care tips and routines
- Stress-relief content
- Local market positioning

### E-commerce Products
- Product benefits and use cases
- Problem-solution narratives
- User testimonials and reviews
- Limited-time offers and exclusives

## 🧠 Memory System

The agent continuously learns and stores:

- Competitor strategies and their effectiveness
- Successful video formats by niche
- Trending topics and seasonal themes
- Platform-specific best practices

## ⚙️ Configuration

### For Claude Desktop (Agents):
1. Copy `marketing_guy.agent` to `~/.claude/agents/`
2. Restart Claude Desktop
3. Access via `/marketing_guy`

### For Claude App:
1. Go to Settings > Skills
2. Upload `marketing-guy.skill` (or use slash command)
3. Access via `/marketing-guy`

## 📈 Platform-Specific Optimization

### Instagram Reels
- 15-30 seconds optimal
- Vertical 9:16 format
- Trending audio essential
- Text overlays for sound-off viewing

### YouTube Shorts
- 30-60 seconds optimal
- Vertical 9:16 format
- Stronger storytelling allowed
- Keyword-rich descriptions

### LinkedIn Videos
- 30-45 seconds optimal
- Educational tone
- Professional presentation
- Industry-specific hashtags

## 🤝 Contributing

1. Fork this repository
2. Make your changes
3. Submit a pull request
4. Test with sample prompts

## 📝 License

Open source - feel free to modify and use for your marketing needs.

## 🙋 Support

For questions or custom domain specialization, open an issue with:
- Your business niche
- Target platforms
- Specific marketing goals

## 🎯 Best Practices

1. **Be specific**: "organic face cream for oily skin" beats "face cream"
2. **Include location**: "Gurgaon construction" targets local audience
3. **Add context**: "first-time home buyer" creates relatability
4. **Mix categories**: Combine product + benefit + local angle
5. **Test variations**: Use the multiple script outputs for A/B testing

## 📞 Contact

For custom agent development or advanced marketing automation setups, contact the project maintainer.