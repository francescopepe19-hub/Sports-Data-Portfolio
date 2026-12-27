# Social Network Analysis of Football Passing Networks

## Goal

To apply three Social Network Analysis (SNA) metrics — Degree, Closeness and Betweenness Centrality — to gain insights into a team's passing network and understand how it played a specific match.

- **DEGREE CENTRALITY**: measures how connected a player is within the passing network, highlighting players involved in many passing interactions.
- **CLOSENESS CENTRALITY**: measures how close a player is to all other players in the network, providing insights into their overall accessibility within the passing network.
- **BETWEENNESS CENTRALITY**: measures how often a player lies on the shortest paths connecting other players, highlighting potential link players or bridges within the network.

## Case Study

Analysing the performances of Argentina and France in the 2022 FIFA World Cup Final, focusing on how their passing networks and playing patterns changed across different phases of the match.

## Approach

- Getting an initial overview of the match by consulting summary statistics.
- Extracting, cleaning and transforming data from StatsBomb Open Data.
- Calculating Degree, Closeness and Betweenness Centrality for the players.
- Analysing the results to understand the teams' playing patterns and how they evolved throughout the match.

## Project Materials

The project includes two slide presentations, one Python notebook and a supplementary analysis.

1. **SNA_1 – Introduction and Overall Results**
   - Why Social Network Analysis?
   - Who can benefit from it?
   - Introduction and methodological choices
   - Results
   - Final considerations, limitations and references

2. **SNA_2 – Argentina's Match Phases**
   - Focus on Argentina's phases 1, 2, 4 and 5.

3. **Python Notebook – Data Extraction and Preprocessing**
   - Loading the original dataset.
   - Extracting the relevant data.
   - Cleaning and transforming the data into the required format.

4. **Phases – Match Analysis**
   - A brief analysis of the different phases of the match, providing context for the comparison with the results of the experiment.
