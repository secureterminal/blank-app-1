import streamlit as st
import pandas as pd
import numpy as np
import plotly.express as px
import folium
from streamlit_folium import st_folium
from folium.plugins import MarkerCluster
import pyxlsb  # For reading .xlsb files

# Page config
st.set_page_config(page_title="Sites Dashboard - South Zone", layout="wide", initial_sidebar_state="expanded")

# Title
st.title("📡 Sites Operational Dashboard")
st.markdown("**Zone:** South | Real-time site status and geospatial insights")

# --- File Upload for .xlsb ---
st.sidebar.header("📂 Upload Data")
uploaded_file = st.sidebar.file_uploader("Upload Tenant-Site (.xlsb)", type=["xlsb"])

if uploaded_file is not None:
    try:
        # Read .xlsb file, sheet 'Tenant-Site'
        df = pd.read_excel(uploaded_file, sheet_name='Tenant-Site', engine='pyxlsb')
        st.success("File uploaded successfully!")
        
        # Ensure 'Zone' is filtered to 'South'
        if 'Zone' in df.columns:
            df = df[df['Zone'] == 'South']
        else:
            st.warning("'Zone' column not found in the uploaded file. Proceeding without Zone filter.")

        # Ensure required columns exist, fill missing with 'N/A'
        required_cols = ['Tenant Name', 'Region', 'State', 'Site Operational Status', 'EFS Name', 'RTO Name', 
                        'SBC', 'IHS Site ID', 'Site Address', 'Latitude', 'Longitude']
        for col in required_cols:
            if col not in df.columns:
                df[col] = 'N/A'
                st.warning(f"Column '{col}' not found in the data. Filled with 'N/A'.")
        
        # --- Sidebar Filters ---
        st.sidebar.header("🔍 Filters")
        selected_tenants = st.sidebar.multiselect("Tenant Name", options=sorted(df['Tenant Name'].unique()), default=sorted(df['Tenant Name'].unique()))
        selected_regions = st.sidebar.multiselect("Region", options=sorted(df['Region'].unique()), default=sorted(df['Region'].unique()))
        selected_states = st.sidebar.multiselect("State", options=sorted(df['State'].unique()))
        selected_status = st.sidebar.multiselect("Site Operational Status", options=sorted(df['Site Operational Status'].unique()))
        selected_efs = st.sidebar.multiselect("EFS Name", options=sorted(df['EFS Name'].unique()))
        selected_rto = st.sidebar.multiselect("RTO Name", options=sorted(df['RTO Name'].unique()))
        selected_sbc = st.sidebar.multiselect("SBC", options=sorted(df['SBC'].unique()))

        # Apply filters
        filtered_df = df.copy()
        if selected_tenants:
            filtered_df = filtered_df[filtered_df['Tenant Name'].isin(selected_tenants)]
        if selected_regions:
            filtered_df = filtered_df[filtered_df['Region'].isin(selected_regions)]
        if selected_states:
            filtered_df = filtered_df[filtered_df['State'].isin(selected_states)]
        if selected_status:
            filtered_df = filtered_df[filtered_df['Site Operational Status'].isin(selected_status)]
        if selected_efs:
            filtered_df = filtered_df[filtered_df['EFS Name'].isin(selected_efs)]
        if selected_rto:
            filtered_df = filtered_df[filtered_df['RTO Name'].isin(selected_rto)]
        if selected_sbc:
            filtered_df = filtered_df[filtered_df['SBC'].isin(selected_sbc)]

        # --- KPI Cards ---
        total_sites = len(filtered_df)
        mtn_sites = len(filtered_df[filtered_df['Tenant Name'] == 'MTN'])
        airtel_sites = len(filtered_df[filtered_df['Tenant Name'] == 'Airtel'])

        col1, col2, col3, col4 = st.columns(4)
        with col1:
            st.metric("🗼 Total Sites", f"{total_sites:,}")
        with col2:
            st.metric("📶 MTN Sites", f"{mtn_sites:,}", delta=f"{mtn_sites/total_sites*100:.1f}%" if total_sites else 0)
        with col3:
            st.metric("📱 Airtel Sites", f"{airtel_sites:,}", delta=f"{airtel_sites/total_sites*100:.1f}%" if total_sites else 0)
        with col4:
            operational = len(filtered_df[filtered_df['Site Operational Status'] == 'Operational'])
            st.metric("✅ Operational", f"{operational:,}", delta=f"{operational/total_sites*100:.1f}%" if total_sites else 0)

        # --- Tabs ---
        tab1, tab2 = st.tabs(["📊 Site Analytics", "🗺️ Geospatial View"])

        with tab1:
            colA, colB = st.columns([2, 1])

            with colA:
                st.subheader("Site Status Distribution")
                status_counts = filtered_df['Site Operational Status'].value_counts().reset_index()
                status_counts.columns = ['Status', 'Count']
                fig_pie = px.pie(status_counts, values='Count', names='Status', color='Status',
                                color_discrete_map={'Operational': '#10a300', 'Down': '#ff3b30', 'Partial': '#ffcc00', 'Under Maintenance': '#8e8e93'})
                st.plotly_chart(fig_pie, use_container_width=True)

            with colB:
                st.subheader("Tenant Breakdown")
                tenant_counts = filtered_df['Tenant Name'].value_counts().reset_index()
                tenant_counts.columns = ['Tenant', 'Sites']
                fig_bar = px.bar(tenant_counts, x='Tenant', y='Sites', text='Sites', color='Tenant',
                                color_discrete_sequence=px.colors.qualitative.Bold)
                fig_bar.update_traces(textposition='outside')
                st.plotly_chart(fig_bar, use_container_width=True)

            st.subheader("Detailed Site Table")
            display_cols = ['IHS Site ID', 'Site Address', 'Tenant Name', 'Site Operational Status',
                            'State', 'Region', 'EFS Name', 'RTO Name', 'SBC', 'Latitude', 'Longitude']
            st.dataframe(filtered_df[display_cols].reset_index(drop=True), use_container_width=True, height=500)

        with tab2:
            st.subheader("Site Locations Map")

            if not filtered_df.empty:
                # Validate Latitude and Longitude
                filtered_df = filtered_df[filtered_df['Latitude'].notnull() & filtered_df['Longitude'].notnull()]
                if filtered_df.empty:
                    st.error("No valid Latitude/Longitude data available for mapping.")
                else:
                    # Center map on average coordinates
                    center_lat = filtered_df['Latitude'].mean()
                    center_lon = filtered_df['Longitude'].mean()

                    m = folium.Map(location=[center_lat, center_lon], zoom_start=8, tiles="CartoDB positron")

                    marker_cluster = MarkerCluster().add_to(m)

                    # Color coding
                    status_color = {
                        'Operational': 'green',
                        'Down': 'red',
                        'Partial': 'orange',
                        'Under Maintenance': 'gray'
                    }

                    for _, row in filtered_df.iterrows():
                        popup_html = f"""
                        <b>{row['IHS Site ID']}</b><br>
                        Address: {row['Site Address']}<br>
                        Tenant: {row['Tenant Name']}<br>
                        Status: <strong>{row['Site Operational Status']}</strong><br>
                        <a href="https://www.google.com/maps/dir/?api=1&destination={row['Latitude']},{row['Longitude']}" target="_blank">
                        🔗 Get Directions
                        </a>
                        """
                        folium.CircleMarker(
                            location=[row['Latitude'], row['Longitude']],
                            radius=6,
                            color=status_color.get(row['Site Operational Status'], 'blue'),
                            fill=True,
                            fill_color=status_color.get(row['Site Operational Status'], 'blue'),
                            popup=folium.Popup(popup_html, max_width=300),
                            tooltip=row['IHS Site ID']
                        ).add_to(marker_cluster)

                    # Display map
                    st_folium(m, use_container_width=True, height=600)
            else:
                st.warning("No sites match the current filters.")

        # --- Footer ---
        st.markdown("---")
        st.caption("Dashboard auto-refreshes with data updates • Zone: **South** • Built with ❤️ using Streamlit")

    except Exception as e:
        st.error(f"Error loading .xlsb file: {str(e)}")
        st.info("Please ensure the file is a valid .xlsb file with a 'Tenant-Site' sheet and the required columns.")
else:
    st.info("Please upload a .xlsb file to visualize the dashboard.")