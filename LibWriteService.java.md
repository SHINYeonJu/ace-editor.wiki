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

public class LibWriteService {
	
	private String path;
	String rLine="";
	
	public LibWriteService(String path) {
		super();
		this.path = path;
	}
    
	public void write() throws Exception {
		FileInputStream fis = null;
		
		try{
			fis = new FileInputStream(this.path);
			BufferedReader in = new BufferedReader(new InputStreamReader(fis, "UTF-8"));
			BufferedWriter out = new BufferedWriter(new FileWriter(new File(this.path+"_new")));

			while((rLine=in.readLine())!=null){
				out.write(rLine + "\r\n");
				
				System.out.println("write::"+rLine);
				out.flush();
			}
			out.close();
		} finally {
			if (fis != null) {
				try {
					fis.close();
					
				} catch (Exception e) {
					e.printStackTrace();
				}
			}
		}
	}
	
	public void replaceNch(String oldStr, String a) {
		String result = oldStr;
		System.out.println("===========================");
		System.out.println("replaceNch str::"+oldStr);
		System.out.println("replaceNch a::"+a);
		result.replace(oldStr, a);
		System.out.println("replaceNch result::"+result);
	}
}