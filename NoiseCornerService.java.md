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

import org.apache.log4j.Logger;

import com.skhynix.conference.common.service.CnfCommonService;

public class NoiseCornerService {
	
	private String path;
	
	public NoiseCornerService(String path) {
		super();
		this.path = path;
	}
    
	public HashMap<String, Double> extra() throws Exception {
		String key = "";
		String value="";
		HashMap<String, Double> map = new HashMap<String, Double>();
		FileInputStream fis = null;
		List pList = new ArrayList<String>();
		
		try{
			fis = new FileInputStream(this.path);
			BufferedReader in = new BufferedReader(new InputStreamReader(fis, "UTF-8"));
			String rLine="";
			String pName=null;
			//BufferedReader in = new BufferedReader(new InputStreamReader(new FileInputStream(file), "UTF-8"));
			while((rLine=in.readLine())!=null){
				//System.out.println(new String(readBuffer));
				
				
				if(rLine.startsWith("+NOIA=")){
					Double result = this.refineValue(rLine.split("=")[1]);
					map.put("+NOIA", result);
				}else if(rLine.startsWith("+NOIB=")){
					Double result = this.refineValue(rLine.split("=")[1]);
					map.put("+NOIB", result);
				}else if(rLine.startsWith("+NOIC=")){
					Double result = this.refineValue(rLine.split("=")[1]);
					map.put("+NOIC", result);
				}
			}

		} finally {
			if (fis != null) {
				try {
					fis.close();
				} catch (Exception e) {
				}
			}
		}
		return map;
	}
	
	private Double refineValue(String str) {
		BigDecimal bd = new BigDecimal(str).setScale(5, RoundingMode.FLOOR);
		Double origin = bd.doubleValue();
		return origin;
	}
}