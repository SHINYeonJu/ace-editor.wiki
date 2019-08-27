package rndPortalDev;

import java.text.DecimalFormat;
import java.util.HashMap;
import java.util.LinkedHashMap;

import org.springframework.beans.factory.annotation.Autowired;

import com.skhynix.dmr.noise.service.LibReaderService;
import com.skhynix.dmr.noise.service.LibWriteService;
import com.skhynix.dmr.noise.service.NoiseCornerService;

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
    	noiseCorner.extraPMNFile();
    	noiseCorner.extraLIBFile();
    	noiseCorner.writeLIBFile();
    	
    }
    
    private void writeLIBFile(){
    	try {
    		LibWriteService libWrite = new LibWriteService("C:\\test\\HL110LP_V0.4.0_nch.LIB");
    		libWrite.write();
			
		} catch (Exception e) {
			// TODO Auto-generated catch block
			e.printStackTrace();
		}
    }
    
    private void extraLIBFile(){
    	try {
    		LibReaderService libRead = new LibReaderService("C:\\test\\HL110LP_V0.4.0_nch.LIB");

			
			HashMap<String, String> libNoi =libRead.extra();
			
			System.out.println("::::::::::::::::::::::::::::::::::::");
			String libNoiA = libNoi.get("+ noia_nch = '");
			String libNoiB = libNoi.get("+ noib_nch = '");
			String libNoiC = libNoi.get("+ noic_nch = '");
			//////////////////////////////////////////////////////////
			System.out.println("libNoiA:::::::::::::::::::::"+libNoiA);
			System.out.println("libNoiB:::::::::::::::::::::"+libNoiB);
			System.out.println("libNoic:::::::::::::::::::::"+libNoiC);
			
			String noia_nch = libRead.replaceNch(libNoiA,libNoiaA,libNoibA);
			String noib_nch = libRead.replaceNch(libNoiB,libNoiaB,libNoibB);
			String noic_nch = libRead.replaceNch(libNoiC,libNoiaC,libNoibC);
						
			
		} catch (Exception e) {
			// TODO Auto-generated catch block
			e.printStackTrace();
		}
    }
    private void extraPMNFile() {
    	try {
    		NoiseCornerService pmnMin = new NoiseCornerService("C:\\test\\nhvs18_min.pmn");
    		NoiseCornerService pmnMed = new NoiseCornerService("C:\\test\\nhvs18_med.pmn");
    		NoiseCornerService pmnMax = new NoiseCornerService("C:\\test\\nhvs18_max.pmn");

			
			HashMap<String, Double> noiMin =pmnMin.extra();
			HashMap<String, Double> noiMed =pmnMed.extra();
			HashMap<String, Double> noiMax =pmnMax.extra();
			
			Double pmnMinA = noiMin.get("+NOIA");
			Double pmnMinB = noiMin.get("+NOIB");
			Double pmnMinC = noiMin.get("+NOIC");
			
			Double pmnMedA = noiMed.get("+NOIA");
			Double pmnMedB = noiMed.get("+NOIB");
			Double pmnMedC = noiMed.get("+NOIC");
			
			Double pmnMaxA = noiMax.get("+NOIA");
			Double pmnMaxB = noiMax.get("+NOIB");
			Double pmnMaxC = noiMax.get("+NOIC");
			
			//a,b값을 구하기
			libNoiaA = String.format("%.4E",pmnMedA - pmnMinA);
			libNoiaB = String.format("%.4E",pmnMedB - pmnMinB);
			libNoiaC = String.format("%.4E",pmnMedC - pmnMinC);
			
			libNoibA = String.format("%.4E",pmnMaxA - pmnMedA);
			libNoibB = String.format("%.4E",pmnMaxB - pmnMedB);
			libNoibC = String.format("%.4E",pmnMaxC - pmnMedC);
			
			System.out.println("pmnMin::NOIA::"+pmnMinA);
			System.out.println("pmnMin::NOIB::"+pmnMinB);
			System.out.println("pmnMin::NOIC::"+pmnMinC);
			
			System.out.println("pmnMed::NOIA::"+pmnMedA);
			System.out.println("pmnMed::NOIB::"+pmnMedB);
			System.out.println("pmnMed::NOIC::"+pmnMedC);
			
			System.out.println("pmnMax::NOIA::"+pmnMaxA);
			System.out.println("pmnMax::NOIB::"+pmnMaxB);
			System.out.println("pmnMax::NOIC::"+pmnMaxC);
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
    }
}
