package rndPortalDev;

import java.text.DecimalFormat;
import java.util.HashMap;
import java.util.LinkedHashMap;

import com.skhynix.dmr.noise.service.LibConverter;
import com.skhynix.dmr.noise.service.PmnReader;
import com.skhynix.dmr.noise.type.PmnMapKey;

public class NoiseCorner {
	String libNoiaA = ""; //1.1 pmn파일에서 추출하여 계산한 값
	String libNoiaB = "";
	String libNoiaC = "";
	
	String libNoibA = "";
	String libNoibB = "";
	String libNoibC = "";
	
	String noia_nch = ""; //1-1 치환문자열
	String noib_nch = "";
	String noic_nch = "";
    
    public static void main(String[] args) {
    	NoiseCorner noiseCorner = new NoiseCorner();
    	String minPath = "C:\\test\\nhvs18_min.pmn";
		String medPath = "C:\\test\\nhvs18_med.pmn";
		String maxPath = "C:\\test\\nhvs18_max.pmn";
    	PmnReader pmn = noiseCorner.extraPMNFile(minPath, medPath, maxPath);
    	
    	String libPath = "C:\\test\\HL110LP_V0.4.0_nch.LIB";
    	noiseCorner.extraLIBFile(libPath, pmn);
    	// noiseCorner.writeLIBFile();
    	
    }
    
    private void extraLIBFile(String libPath, PmnReader pmn){
    	try {
    		// Read => 어떤 파일
    		// readLine 읽으면서 변경할 값이 있으면 replace 하고 => 무엇을 어떻게 변경할지
    		// BufferWriter 추가를 함
    		// 파일로도 저장하고 => 어떤 파일로 저장할 것인가
    		// DB에도 저장하고
    		
    		LibConverter libConverter = new LibConverter(libPath);
    		libConverter.process(pmn);
    		
    		
    		
			/*
			 * LibReaderService libRead = new LibReaderService(libPath);
			 * 
			 * HashMap<String, String> libNoi =libRead.extra();
			 * 
			 * System.out.println("::::::::::::::::::::::::::::::::::::"); String libNoiA =
			 * libNoi.get("+ noia_nch = '"); String libNoiB = libNoi.get("+ noib_nch = '");
			 * String libNoiC = libNoi.get("+ noic_nch = '");
			 * //////////////////////////////////////////////////////////
			 * System.out.println("libNoiA:::::::::::::::::::::"+libNoiA);
			 * System.out.println("libNoiB:::::::::::::::::::::"+libNoiB);
			 * System.out.println("libNoic:::::::::::::::::::::"+libNoiC);
			 * 
			 * String noia_nch = libRead.replaceNch(libNoiA,libNoiaA,libNoibA); String
			 * noib_nch = libRead.replaceNch(libNoiB,libNoiaB,libNoibB); String noic_nch =
			 * libRead.replaceNch(libNoiC,libNoiaC,libNoibC);
			 */
						
			
		} catch (Exception e) {
			// TODO Auto-generated catch block
			e.printStackTrace();
		}
    }
    private PmnReader extraPMNFile(String minPath, String medPath, String maxPath) {
    	PmnReader pmn = null;
    	try {
    		pmn = new PmnReader(minPath, medPath, maxPath);
    		
			//a,b값을 구하기
			libNoiaA = pmn.getLibNoiA(PmnMapKey.A);
			libNoiaB = pmn.getLibNoiA(PmnMapKey.B);
			libNoiaC = pmn.getLibNoiA(PmnMapKey.C);
			
			libNoibA = pmn.getLibNoiB(PmnMapKey.A);
			libNoibB = pmn.getLibNoiB(PmnMapKey.B);
			libNoibC = pmn.getLibNoiB(PmnMapKey.C);
			
			///////////////////////////////////////////////////////////
			System.out.println("::::::::::::::::::::::::::::::::::::");
			System.out.println("libNoiaA::"+libNoiaA);
			System.out.println("libNoiaB::"+libNoiaB);
			System.out.println("libNoiaC::"+libNoiaC);
			
			System.out.println("libNoibA::"+libNoibA);
			System.out.println("libNoibB::"+libNoibB);
			System.out.println("libNoibC::"+libNoibC);
			System.out.println("::::::::::::::::::::::::::::::::::::");
			//////////////////////////////////////////////////////////
			/*			
			System.out.println("pmnMin::"+noiMin);
			System.out.println("pmnMed::"+noiMed);
			System.out.println("pmnMax::"+noiMax);
			*/
			
		} catch (Exception e) {
			// TODO Auto-generated catch block
			e.printStackTrace();
		}
    	return pmn;
    }
}
