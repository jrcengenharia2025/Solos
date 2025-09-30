# Solos
Automatização 
-- schemas iniciais
CREATE TABLE users (
  id uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  name text NOT NULL,
  email text UNIQUE NOT NULL,
  password_hash text NOT NULL,
  role text NOT NULL DEFAULT 'engineer',
  created_at timestamptz DEFAULT now()
);

CREATE TABLE projects (
  id uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  name text NOT NULL,
  client text,
  site geometry(Point,4326), -- PostGIS
  description text,
  created_by uuid REFERENCES users(id),
  created_at timestamptz DEFAULT now()
);

CREATE TABLE boreholes (
  id uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  project_id uuid REFERENCES projects(id) ON DELETE CASCADE,
  name text,
  coord geometry(Point,4326),
  elevation_m numeric,
  drilled_at date,
  drilled_by text
);

CREATE TABLE borehole_layers (
  id uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  borehole_id uuid REFERENCES boreholes(id) ON DELETE CASCADE,
  top_depth_m numeric NOT NULL,
  bottom_depth_m numeric NOT NULL,
  material_type text,
  unit_weight_kn_m3 numeric,
  phi_deg numeric,
  cohesion_kpa numeric,
  description text
);

CREATE TABLE lab_tests (
  id uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  project_id uuid REFERENCES projects(id) ON DELETE CASCADE,
  borehole_id uuid REFERENCES boreholes(id),
  test_type text NOT NULL, -- e.g., "CPT","Consolidation","UCS"
  input_json jsonb,
  results_json jsonb,
  performed_at date,
  performed_by text
);

CREATE TABLE analyses (
  id uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  project_id uuid REFERENCES projects(id) ON DELETE CASCADE,
  name text,
  analysis_type text, -- e.g., "slope_stability","fem","settlement"
  input_json jsonb,
  result_json jsonb,
  created_at timestamptz DEFAULT now(),
  created_by uuid REFERENCES users(id)
);
