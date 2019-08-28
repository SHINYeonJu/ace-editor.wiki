package com.skhynix.dmr.noise.service;

import java.io.BufferedReader;
import java.io.FileInputStream;
import java.io.InputStreamReader;
import java.math.BigDecimal;
import java.math.RoundingMode;
import java.util.ArrayList;
import java.util.HashMap;
import java.util.LinkedHashMap;
import java.util.List;

import com.skhynix.dmr.noise.type.PmnMapKey;

public class PmnReader {
	
	private HashMap<PmnMapKey, Double> minMap;
	private HashMap<PmnMapKey, Double> medMap;
	private HashMap<PmnMapKey, Double> maxMap;
	
	public PmnReader(String minPath, String medPath, String maxPath) throws Exception {
		this.minMap = this.extra(minPath);
		this.medMap = this.extra(medPath);
		this.maxMap = this.extra(maxPath);
	}
	
	public String getMed(PmnMapKey key) {
		return String.format("%.4E", this.medMap.get(key));
	}
	
	public String getLibNoiA(PmnMapKey key) {
		Double med = this.medMap.get(key);
		Double min = this.minMap.get(key);
		return String.format("%.4E",med - min);
	}
	
	public String getLibNoiB(PmnMapKey key) {
		Double med = this.medMap.get(key);
		Double max = this.maxMap.get(key);
		return String.format("%.4E",max - med);
	}
    
	private HashMap<PmnMapKey, Double> extra(String path) throws Exception {
		HashMap<PmnMapKey, Double> newMap = new HashMap<PmnMapKey, Double>();
		FileInputStream fis = null;
		BufferedReader in = null;
		
		try{
			fis = new FileInputStream(path);
			in = new BufferedReader(new InputStreamReader(fis, "UTF-8"));
			String rLine="";
			//BufferedReader in = new BufferedReader(new InputStreamReader(new FileInputStream(file), "UTF-8"));
			while((rLine=in.readLine())!=null){
				//System.out.println(new String(readBuffer));
				
				
				if(rLine.startsWith("+NOIA=")){
					Double result = this.refineValue(rLine.split("=")[1]);
					newMap.put(PmnMapKey.A, result);
				}else if(rLine.startsWith("+NOIB=")){
					Double result = this.refineValue(rLine.split("=")[1]);
					newMap.put(PmnMapKey.B, result);
				}else if(rLine.startsWith("+NOIC=")){
					Double result = this.refineValue(rLine.split("=")[1]);
					newMap.put(PmnMapKey.C, result);
				}
			}

		} finally {
			if (fis != null) {
				try {
					fis.close();
				} catch (Exception e) {}
			}
			if (in != null) {
				try {
					in.close();
				} catch (Exception e) {}
			}
		}
		return newMap;
	}
	
	private Double refineValue(String str) {
		BigDecimal bd = new BigDecimal(str);
		Double origin = bd.doubleValue();
		return origin;
	}
}