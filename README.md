# SQL-projects-from-DataLab
Some of the projects from DataCamp

# Project:Impact Analysis of NGO Initiatives
-- highest_donation_assignments
WITH total_donations AS (
    SELECT 
        d.assignment_id, 
        drs.donor_type, 
        ROUND(SUM(d.amount), 2) AS rounded_total_donation_amount
    FROM donations AS d
    INNER JOIN donors AS drs 
	 	ON d.donor_id = drs.donor_id
    GROUP BY d.assignment_id, drs.donor_type
	)
SELECT asgn.assignment_name, asgn.region, td.rounded_total_donation_amount, td.donor_type
FROM total_donations AS td
	INNER JOIN assignments AS asgn
		ON td.assignment_id = asgn.assignment_id
ORDER BY td.rounded_total_donation_amount DESC
LIMIT 5;

-- top_regional_impact_assignments
WITH 
	donations_count AS
		(SELECT 
			d.assignment_id,
			COUNT(d.donation_id) AS num_total_donations
		FROM public.donations AS d
		GROUP BY d.assignment_id),
	rank_in_region AS
		(SELECT 
			a.assignment_name,
			a.region,
			a.impact_score,
			dc.num_total_donations,
			ROW_NUMBER() OVER (
				PARTITION BY a.region 
				ORDER BY a.impact_score DESC
			) AS rank
		FROM public.assignments AS a
		INNER JOIN donations_count AS dc
			ON a.assignment_id = dc.assignment_id)
SELECT
	rr.assignment_name,
	rr.region,
	rr.impact_score,
	rr.num_total_donations
FROM rank_in_region AS rr
WHERE rr.rank = 1
ORDER BY rr.region;

# Project: Exploring London's Travel Network
-- most_popular_transport_types
SELECT journey_type, SUM(journeys_millions) AS total_journeys_millions
FROM TFL.JOURNEYS
GROUP BY journey_type
ORDER BY total_journeys_millions DESC

-- emirates_airline_popularity
SELECT month, year, ROUND(journeys_millions, 2) AS rounded_journeys_millions
FROM TFL.JOURNEYS
WHERE JOURNEY_TYPE = 'Emirates Airline' AND ROUNDED_JOURNEYS_MILLIONS IS NOT NULL
ORDER BY rounded_journeys_millions DESC
LIMIT 5

-- least_popular_years_tube
SELECT year, journey_type, SUM(journeys_millions) AS total_journeys_millions
FROM TFL.JOURNEYS
WHERE journey_type = 'Underground & DLR'
GROUP BY year, journey_type
ORDER BY total_journeys_millions
LIMIT 5
