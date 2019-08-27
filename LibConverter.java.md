package com.skhynix.dmr.noise.service;

import java.io.BufferedReader;
import java.io.BufferedWriter;
import java.io.File;
import java.io.FileInputStream;
import java.io.FileNotFoundException;
import java.io.FileWriter;
import java.io.IOException;
import java.io.InputStreamReader;
import java.io.UnsupportedEncodingException;
import java.util.ArrayList;
import java.util.HashMap;
import java.util.Iterator;

import com.skhynix.dmr.noise.type.PmnMapKey;

public class LibConverter {
	
	private String readFilePath;
	private BufferedReader in;
	private BufferedWriter out;
	
	public LibConverter(String readFilePath) {
		this.readFilePath = readFilePath;
	}
	
	public void process(PmnReader pmn) {
		try {
			this.read();
			this.convertAndWriteBuffer(pmn);
			this.write();
		} catch (IOException e) {
			// TODO Auto-generated catch block
			e.printStackTrace();
		} finally {
			// TODO in/out close
		}
		
	}

	private void read() throws IOException {
		FileInputStream fis = new FileInputStream(this.readFilePath);
		this.in = new BufferedReader(new InputStreamReader(fis, "UTF-8"));
	}
	
	private void convertAndWriteBuffer(PmnReader pmn) throws IOException {
		this.out = new BufferedWriter(new FileWriter(new File(this.readFilePath+"_new")));
		
		String rLine="";
		while ((rLine = this.in.readLine()) != null) {
			PmnMapKey key = null;
			if (this.hasA(rLine)) {
				key = PmnMapKey.A;
			} else if (this.hasB(rLine)) {
				key = PmnMapKey.B;
			} else if (this.hasC(rLine)) {
				key = PmnMapKey.C;
			}
			
			String newLine = key == null ? rLine : this.replaceNch(rLine, pmn.getLibNoiA(key), pmn.getLibNoiB(key));
			System.out.println(newLine);
			out.append(newLine + "\r\n");
		}
	}
	
	private void write() throws IOException {
		out.flush();
	}
	
	private String replaceNch(String oldStr, String a, String b) {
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
	
	private boolean hasA(String str) {
		return str.startsWith("+ noia_nch = '");
	}
	
	private boolean hasB(String str) {
		return str.startsWith("+ noib_nch = '");
	}
	
	private boolean hasC(String str) {
		return str.startsWith("+ noic_nch = '");
	}
}
