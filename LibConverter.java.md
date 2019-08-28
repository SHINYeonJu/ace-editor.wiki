package com.skhynix.dmr.noise.service;

import java.io.BufferedReader;
import java.io.BufferedWriter;
import java.io.File;
import java.io.FileInputStream;
import java.io.FileNotFoundException;
import java.io.FileWriter;
import java.io.IOException;
import java.io.InputStreamReader;
import java.io.StringReader;
import java.io.UnsupportedEncodingException;
import java.util.ArrayList;
import java.util.HashMap;
import java.util.Iterator;

import com.skhynix.dmr.noise.type.PmnMapKey;
import com.skhynix.dmr.noise.type.UserDefenedParametersStep;

public class LibConverter {
	
	final String TARGET_TITLE = "USER DEFINED PARAMETERS";
	final String KEYWORD_NOIA = "noia";
	final String KEYWORD_NOIB = "noib";
	final String KEYWORD_NOIC = "noic";
	
	private String readFilePath;
	private BufferedReader in;
	private BufferedWriter out;
	private String origin;
	
	public LibConverter(String readFilePath) {
		this.readFilePath = readFilePath;
	}
	
	public void process(PmnReader pmn) {
		try {
			this.read();
			this.convertParam(pmn);
			this.convertUserDefinedParameters(pmn);
			// this.write();
		} catch (IOException e) {
			// TODO Auto-generated catch block
			e.printStackTrace();
		}
	}

	private void read() throws IOException {
		FileInputStream fis = new FileInputStream(this.readFilePath);
		BufferedReader read = new BufferedReader(new InputStreamReader(fis, "UTF-8"));
		StringBuilder builder = new StringBuilder();
		String line = "";
		try {
			while ((line = read.readLine()) != null ) {
				builder.append(line + "\r\n");
			}
			this.origin = builder.toString();
		} catch (IOException e) {
			
		} finally {
			fis.close();
			read.close();
		}
		
	}
	
	private void convertParam(PmnReader pmn) throws IOException {
		StringReader reader = new StringReader(this.origin);
		BufferedReader bufferedReader = new BufferedReader(reader);
		StringBuilder builder = new StringBuilder();
		String rLine="";
		
		try {
			while ((rLine = bufferedReader.readLine()) != null) {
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
				builder.append(newLine + "\r\n");
			}
			this.origin = builder.toString();
		} catch (IOException e) {
			
		} finally {
			reader.close();
			bufferedReader.close();
		}
		
		// System.out.println("ORIGIN" + this.origin);
	}
	
	private void write() throws IOException {
		out.flush();
	}
	
	private String replaceNch(String oldStr, String a, String b) {
		String result = oldStr;
		/*
		 * System.out.println("===========================");
		 * System.out.println("replaceNch str::"+oldStr);
		 * System.out.println("replaceNch a::"+a);
		 * System.out.println("replaceNch b::"+b);
		 */
		result = oldStr.replaceFirst("0.0000E[+]00", a);
		result = result.replace("0.0000E+00", b);
		
		// System.out.println("replaceNch result::"+result);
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

	private void convertUserDefinedParameters(PmnReader pmn) throws IOException {
		StringReader reader = new StringReader(this.origin);
		BufferedReader bufferedReader = new BufferedReader(reader);
		StringBuilder builder = new StringBuilder();
		String rLine="";
		
		UserDefenedParametersStep step = UserDefenedParametersStep.FIND_TITLE;
		
		try {
			while ((rLine = bufferedReader.readLine()) != null) {
				String newLine = rLine;
				boolean hasKeyword = false;
				int end = -1;
				String mod = null;
				String convertLine = null;
				
				switch (step) {
					case FIND_TITLE:
						if (rLine.contains(TARGET_TITLE)) {
							step = UserDefenedParametersStep.FIND_NOIA;
						}
						break;
					case FIND_NOIA:
						hasKeyword = rLine.contains(this.KEYWORD_NOIA);
						if (!hasKeyword) {
							break;
						}
						end = rLine.lastIndexOf("+");
						mod = rLine.substring(end);
						convertLine = "+" + this.rpad(this.KEYWORD_NOIA, 9) + " = " + pmn.getMed(PmnMapKey.A) + " " + mod;
						newLine = convertLine;
						step = UserDefenedParametersStep.FIND_NOIB;
						break;
					case FIND_NOIB:
						hasKeyword = rLine.contains(this.KEYWORD_NOIB);
						if (!hasKeyword) {
							break;
						}
						end = rLine.lastIndexOf("+");
						mod = rLine.substring(end);
						convertLine = "+" + this.rpad(this.KEYWORD_NOIB, 9) + " = " + pmn.getMed(PmnMapKey.B) + " " + mod;
						newLine = convertLine;
						step = UserDefenedParametersStep.FIND_NOIC;
						break;
					case FIND_NOIC:
						hasKeyword = rLine.contains(this.KEYWORD_NOIC);
						if (!hasKeyword) {
							break;
						}
						end = rLine.lastIndexOf("+");
						mod = rLine.substring(end);
						convertLine = "+" + this.rpad(this.KEYWORD_NOIC, 9) + " = " + pmn.getMed(PmnMapKey.C) + " " + mod;
						newLine = convertLine;
						step = UserDefenedParametersStep.END;
						break;
					default:
						break;
				}
				builder.append(newLine + "\r\n");
			}
			this.origin = builder.toString();
			System.out.println("ORIGIN" + this.origin);
		} catch (IOException e) {
			
		} finally {
			reader.close();
			bufferedReader.close();
		}
	}
	
	private String rpad(String key, int length) {
		return String.format("%1$-" + length + "s", key);
	}
}
