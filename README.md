# AgroYield AI

A React application for exploring oilseed crop rankings, treatment comparisons, regional guidance, and farmer success tools.

## 🚀 Features

- **Oilseed crop rankings** - Browse crop performance views and comparison tools.
- **Treatment comparisons** - Review treatment rankings, prices, recommendations, and return estimates.
- **Regional guidance** - Explore climate, soil, expert, and government-scheme information.
- **Farmer success tools** - View leaderboards, challenges, achievements, and progress.
- **Voice assistance** - Use speech controls for supported navigation and page reading.
- **Multilingual interface** - English, Hindi, Gujarati, Punjabi, and Marathi translations.
- **React 18 and Vite** - Build and serve the frontend application.
- **Tailwind CSS** - Style responsive application screens.

## 📋 Prerequisites

- Node.js 18 or higher
- npm, yarn, or pnpm

## 🛠️ Installation

1. Install dependencies:
   ```bash
   npm install
   # or
   yarn install
   ```
   
2. Start the development server:
   ```bash
   npm start
   # or
   yarn start
   ```

## 📁 Project Structure

```
react_app/
├── public/             # Static assets
├── src/
│   ├── components/     # Reusable UI components
│   ├── pages/          # Page components
│   ├── styles/         # Global styles and Tailwind configuration
│   ├── App.jsx         # Main application component
│   ├── Routes.jsx      # Application routes
│   └── index.jsx       # Application entry point
├── .env                # Environment variables
├── index.html          # HTML template
├── package.json        # Project dependencies and scripts
├── tailwind.config.js  # Tailwind CSS configuration
└── vite.config.js      # Vite configuration
```

## Application component guide

| Component | Purpose |
| --- | --- |
| [`LanguageSelector`](src/components/LanguageSelector.jsx) | Lets users switch the interface language from the header. |

## 🧩 Adding Routes

To add new routes to the application, update the `Routes.jsx` file:

```jsx
import { useRoutes } from "react-router-dom";
import HomePage from "pages/HomePage";
import AboutPage from "pages/AboutPage";

const ProjectRoutes = () => {
  let element = useRoutes([
    { path: "/", element: <HomePage /> },
    { path: "/about", element: <AboutPage /> },
    // Add more routes as needed
  ]);

  return element;
};
```

## 🎨 Styling

This project uses Tailwind CSS for styling. The configuration includes:

- Forms plugin for form styling
- Typography plugin for text styling
- Aspect ratio plugin for responsive elements
- Container queries for component-specific responsive design
- Fluid typography for responsive text
- Animation utilities

## 📱 Responsive Design

The app is built with responsive design using Tailwind CSS breakpoints.


## 📦 Deployment

Build the application for production:

```bash
npm run build
```


-------------------------------------------------------------------
| [`VoiceAssistant`](src/components/VoiceAssistant.jsx) | Provides speech controls for supported voice navigation and spoken page content. |
| [`Header`](src/components/ui/Header.jsx) | Provides global navigation and entry points for language selection and sign-in. |
| [`LanguageContext`](src/context/LanguageContext.jsx) | Shares the selected interface locale and translation access across React components. |
| [`NotFound`](src/pages/NotFound.jsx) | Displays the fallback screen for paths that do not match an application route. |
| [`AI ranking methodology page`](src/pages/ai-ranking-engine-methodology-showcase/index.jsx) | Composes the educational page about the ranking methodology. |
| [`AccuracyComparison`](src/pages/ai-ranking-engine-methodology-showcase/components/AccuracyComparison.jsx) | Presents the methodology page accuracy comparison panel. |
| [`AlgorithmInAction`](src/pages/ai-ranking-engine-methodology-showcase/components/AlgorithmInAction.jsx) | Shows how example inputs are used in the ranking walkthrough. |
| [`CropGrowthSimulation`](src/pages/ai-ranking-engine-methodology-showcase/components/CropGrowthSimulation.jsx) | Visualizes crop growth over time under selected treatment scenarios. |
| [`HeroVisualization`](src/pages/ai-ranking-engine-methodology-showcase/components/HeroVisualization.jsx) | Provides the introductory visual for the methodology page. |
| [`InteractiveSliders`](src/pages/ai-ranking-engine-methodology-showcase/components/InteractiveSliders.jsx) | Lets visitors adjust demo parameters used in the methodology explanation. |
| [`ProcessBreakdown`](src/pages/ai-ranking-engine-methodology-showcase/components/ProcessBreakdown.jsx) | Explains the stages presented in the ranking process. |
| [`ScientificValidation`](src/pages/ai-ranking-engine-methodology-showcase/components/ScientificValidation.jsx) | Presents validation information on the methodology page. |
| [`TrustBuilding`](src/pages/ai-ranking-engine-methodology-showcase/components/TrustBuilding.jsx) | Provides trust-oriented context and supporting information for the ranking approach. |
| [`CropComparisonModal`](src/pages/crop-championship-center-interactive-rankings/components/CropComparisonModal.jsx) | Supports side-by-side inspection of selected crops. |
| [`CropRankingTable`](src/pages/crop-championship-center-interactive-rankings/components/CropRankingTable.jsx) | Renders crop ranking rows using the current filter context. |
| [`FilterPanel`](src/pages/crop-championship-center-interactive-rankings/components/FilterPanel.jsx) | Collects ranking filters such as region, season, and farm size. |
| [`MobileCropCards`](src/pages/crop-championship-center-interactive-rankings/components/MobileCropCards.jsx) | Displays crop ranking results in a compact card layout. |
| [`RegionalLeaderboard`](src/pages/crop-championship-center-interactive-rankings/components/RegionalLeaderboard.jsx) | Shows crop performance data grouped by region. |
| [`SeasonalTournament`](src/pages/crop-championship-center-interactive-rankings/components/SeasonalTournament.jsx) | Lets visitors select a season for the crop tournament view. |
| [`SuccessProbabilityCalculator`](src/pages/crop-championship-center-interactive-rankings/components/SuccessProbabilityCalculator.jsx) | Estimates crop success probability from the selected inputs. |
| [`Crop championship page`](src/pages/crop-championship-center-interactive-rankings/index.jsx) | Composes the interactive crop rankings, filters, and comparison tools. |
| [`AchievementBadge`](src/pages/farmer-success-league-community-leaderboards/components/AchievementBadge.jsx) | Displays an achievement badge with optional supporting details. |
| [`ChallengeCard`](src/pages/farmer-success-league-community-leaderboards/components/ChallengeCard.jsx) | Presents a farmer challenge and its join interaction. |
| [`ComparisonTool`](src/pages/farmer-success-league-community-leaderboards/components/ComparisonTool.jsx) | Compares farm metrics with average and top-performer values. |
| [`LeaderboardCard`](src/pages/farmer-success-league-community-leaderboards/components/LeaderboardCard.jsx) | Displays a farmer ranking and related profile details. |
| [`ProgressTracker`](src/pages/farmer-success-league-community-leaderboards/components/ProgressTracker.jsx) | Shows progress toward farming goals and achievements. |
| [`SuccessStoryCard`](src/pages/farmer-success-league-community-leaderboards/components/SuccessStoryCard.jsx) | Presents an individual farmer success story. |
| [`Farmer success league page`](src/pages/farmer-success-league-community-leaderboards/index.jsx) | Composes leaderboards, challenges, progress, and farmer stories. |
| [`Footer`](src/pages/homepage-ai-agricultural-intelligence-platform/components/Footer.jsx) | Provides footer links and supporting page information. |
| [`HeroSection`](src/pages/homepage-ai-agricultural-intelligence-platform/components/HeroSection.jsx) | Introduces the platform and its primary assessment actions. |
| [`SuccessStories`](src/pages/homepage-ai-agricultural-intelligence-platform/components/SuccessStories.jsx) | Highlights farmer stories on the home page. |
| [`TrendingRankings`](src/pages/homepage-ai-agricultural-intelligence-platform/components/TrendingRankings.jsx) | Surfaces trending crop rankings on the home page. |
| [`TrustIndicators`](src/pages/homepage-ai-agricultural-intelligence-platform/components/TrustIndicators.jsx) | Displays the trust indicators featured on the home page. |
| [`ValuePropositions`](src/pages/homepage-ai-agricultural-intelligence-platform/components/ValuePropositions.jsx) | Summarizes the platform benefits presented on the home page. |
| [`Homepage`](src/pages/homepage-ai-agricultural-intelligence-platform/index.jsx) | Composes the home page content sections. |
| [`ClimateAdaptedRankings`](src/pages/regional-intelligence-center-location-specific-insights/components/ClimateAdaptedRankings.jsx) | Shows crop rankings adapted to local climate conditions. |
| [`GovernmentSchemeIntegration`](src/pages/regional-intelligence-center-location-specific-insights/components/GovernmentSchemeIntegration.jsx) | Presents government scheme information for regional farming. |
| [`LocalExpertNetwork`](src/pages/regional-intelligence-center-location-specific-insights/components/LocalExpertNetwork.jsx) | Lists local agricultural experts and their contact options. |
| [`RegionalMap`](src/pages/regional-intelligence-center-location-specific-insights/components/RegionalMap.jsx) | Lets visitors select a region through the regional map. |
| [`RegionalSuccessStories`](src/pages/regional-intelligence-center-location-specific-insights/components/RegionalSuccessStories.jsx) | Highlights farmer stories associated with local regions. |
| [`SoilSpecificGuidance`](src/pages/regional-intelligence-center-location-specific-insights/components/SoilSpecificGuidance.jsx) | Presents farming guidance organized by soil conditions. |
| [`Regional intelligence page`](src/pages/regional-intelligence-center-location-specific-insights/index.jsx) | Composes location-specific rankings, guidance, and support information. |
| [`TreatmentComparisonModal`](src/pages/treatment-rankings-fertilizer-pesticide-intelligence/components/ComparisonModal.jsx) | Compares selected fertilizer and pesticide treatments. |
| [`ExpertRecommendations`](src/pages/treatment-rankings-fertilizer-pesticide-intelligence/components/ExpertRecommendations.jsx) | Presents expert recommendations for treatment choices. |
| [`PriceTracker`](src/pages/treatment-rankings-fertilizer-pesticide-intelligence/components/PriceTracker.jsx) | Displays treatment price information for comparison. |
| [`ROICalculator`](src/pages/treatment-rankings-fertilizer-pesticide-intelligence/components/ROICalculator.jsx) | Estimates return on investment for treatment decisions. |
| [`TreatmentCategoryTabs`](src/pages/treatment-rankings-fertilizer-pesticide-intelligence/components/TreatmentCategoryTabs.jsx) | Switches between treatment ranking categories. |
| [`TreatmentRankingCard`](src/pages/treatment-rankings-fertilizer-pesticide-intelligence/components/TreatmentRankingCard.jsx) | Displays ranked treatment details and comparison actions. |
| [`Treatment rankings page`](src/pages/treatment-rankings-fertilizer-pesticide-intelligence/index.jsx) | Composes treatment rankings, recommendations, price tracking, and ROI tools. |
