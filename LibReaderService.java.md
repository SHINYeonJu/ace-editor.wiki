package com.skhynix.dmr.noise.service;

import java.io.BufferedReader;
import java.io.BufferedWriter;
import java.io.File;
import java.io.FileInputStream;
import java.io.FileWriter;
import java.io.IOException;
import java.io.InputStreamReader;
import java.math.BigDecimal;
import java.math.RoundingMode;
import java.util.ArrayList;
import java.util.HashMap;
import java.util.LinkedHashMap;
import java.util.List;

import org.apache.log4j.Logger;

import com.skhynix.conference.common.service.CnfCommonService;

public class LibReaderService {
	
	private String path;
	
	public LibReaderService(String path) {
		super();
		this.path = path;
	}
    
	public HashMap<String, String> extra() throws Exception {
		String key = "";
		String value="";
		HashMap<String, String> map = new HashMap<String, String>();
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
				
				
				if(rLine.startsWith("+ noia_nch = '")){
					String result = rLine.split("= '")[1];
					map.put("+ noia_nch = '", result);
				}else if(rLine.startsWith("+ noib_nch = '")){
					String result = rLine.split("= '")[1];
					map.put("+ noib_nch = '", result);
				}else if(rLine.startsWith("+ noic_nch =")){
					String result = rLine.split("= '")[1];
					map.put("+ noic_nch = '", result);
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

	public String replaceNch(String oldStr, String a, String b) {
		String result = oldStr;
		System.out.println("===========================");
		System.out.println("replaceNch str::"+oldStr);
		System.out.println("replaceNch a::"+a);
		System.out.println("replaceNch b::"+b);
		result = oldStr.replaceFirst("0.0000E[+]00", a);
		result = result.replace("0.0000E+00", b);
		
		System.out.println("replaceNch result::"+result);
		return result;
	}
}